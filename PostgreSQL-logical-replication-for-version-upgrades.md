## Zero-Downtime PostgreSQL Upgrade and Migration with Logical Replication

Upgrading PostgreSQL can require a lot of downtime as the database is dumped, copied and restored from the old server to the new. In this document we'll investigate using pg's built in logical replication to perform an upgrade and server migration at once. This feature allows you to continuously replicate data changes from the current database to the new one, enabling a seamless cut over once the new database is fully synchronised.

Most of the information in this doc was taken from the following blog posts:
1. https://knock.app/blog/zero-downtime-postgres-upgrades
2. https://news.ycombinator.com/item?id=38616181
3. https://www.cybertec-postgresql.com/en/upgrading-postgres-major-versions-using-logical-replication/


### Key Concepts

Before diving into the steps, it's essential to grasp the core concepts:

  * **Logical Replication:** Unlike physical replication, which deals with byte-for-byte copies of the database cluster, logical replication replicates data changes based on their logical structure (e.g., `INSERT`, `UPDATE`, `DELETE` statements for individual tables). This flexibility allows replication between different major PostgreSQL versions.
  * **Publisher-Subscriber Model:** Logical replication operates on a publish-subscribe model. Your current/old PostgreSQL server will act as the "publisher," and the new PostgreSQL server will be the "subscriber." The publisher creates "publications" for the tables you want to replicate, and the subscriber creates "subscriptions" to receive the data.
  * **Minimal Downtime:** The goal is to keep your application fully operational throughout the migration. This is achieved by first replicating the existing data and then continuously applying new changes. The actual "downtime" is reduced to a brief moment of switching the application's database connection to the new server.

### Pre-Migration Checklist

Before performing the upgrade we need to :

  * **Review Breaking Changes:** Familiarise yourself with the release notes for the new PostgreSQL version(s). Pay close attention to any breaking changes, deprecated features, or changes in default behaviour.
  * **New Server Provisioning:** Set up your new server with the new PostgreSQL version installed and configured.
  * **Network Connectivity:** Verify that the new PostgreSQL server can connect to your existing PostgreSQL 11 server over the network. You will need to configure firewall rules and `pg_hba.conf` on the publisher to allow replication connections from the subscriber.  Eg, add
  `host    replication     all             <new server ip>/32             md5`
  * **Backup:** Perform a full backup of your old PostgreSQL database before starting the migration process if not already in place.
  * **Identify Tables for Replication:** While you can replicate all tables, you might have temporary or log tables that you don't need to migrate. Decide which tables will be part of the replication. All tables included in the publication **must have a primary key or a `REPLICA IDENTITY`** set to `FULL`.

### The Migration and Upgrade Process

#### Step 1: Prepare the Publisher (Old Server)

1.  **Configure `postgresql.conf`:**

      * Set `wal_level` to `logical`. This is required to produce the logical write ahead log needed for a cross version migration.
      * If you are replication across machines, ensure that PostgreSQL is listening on the necessary interfaces.  By default PostgreSQL only binds to the localhost interface, so add `listen = "*"` or `listen = "<ip addr>"`
      * Unlikely required for ALA applications but `max_replication_slots` and `max_wal_senders` should be set to a value sufficient for your replication needs (the default value of 10 for each is a good starting point) if replication is being used for another purpose (backups, standby servers, etc).
      * A server restart is required for these changes to take effect. This is the **only restart** required on the source server and can be scheduled during a maintenance window before the main migration process begins.

    ```ini
    listen = "*" # if required for network access
    # postgresql.conf on the old PostgreSQL server
    wal_level = logical
    max_replication_slots = 10
    max_wal_senders = 10
    ```

2.  **Identify tables without a primary key:**
    Identify any tables missing a primary key with the following SQL query.

    ```sql
    SELECT format('%I.%I', nspname, relname) AS tbl
    FROM pg_class AS c
        JOIN pg_namespace AS n ON c.relnamespace = n.oid
    WHERE c.relkind = 'r'
      AND NOT n.nspname LIKE ANY (ARRAY[E'pg\_%', 'information_schema'])
      AND NOT EXISTS (SELECT FROM pg_index AS i
                      WHERE i.indrelid = c.oid
                        AND i.indisunique AND i.indisvalid
                        AND i.indisready AND i.indislive)
    ORDER BY 1;
    ```

    For any relations identified by this query, enable some sort of replica identity.

    If the table already has a unique constraint, use that constraint as the replica identity:

    ```sql
    ALTER TABLE some_bigger_table REPLICA IDENTITY USING INDEX unique_idx ;
    ```

    If there is no unique constraint and the table is small, use the full row for replica identity:
    
    ```sql
    ALTER TABLE some_table_with_no_updates_deletes REPLICA IDENTITY FULL ;
    ```

    If the table is large, then consider adding a primary key or unique constraint.  The default replica identity in PostgreSQL will automatically use a primary key, so a primary key should be preferred.

3.  **Create a Replication User:**
    Create a dedicated user with the `REPLICATION` privilege. This user will be used by the subscriber to connect to the publisher.

    ```sql
    -- On the old PostgreSQL (publisher) server
    CREATE ROLE replication_user WITH REPLICATION LOGIN PASSWORD 'your_strong_password';
    GRANT SELECT ON ALL TABLES IN SCHEMA public TO replication_user;
    ```

4.  **Create the Publication:**
    Create a publication for the tables you want to replicate. You can create a publication for all tables or specify a subset.

    ```sql
    -- On the PostgreSQL 11 server
    -- To replicate all tables:
    CREATE PUBLICATION my_publication FOR ALL TABLES;

    -- Or, to replicate specific tables:
    CREATE PUBLICATION my_publication FOR TABLE table1, table2, table3;
    ```

#### Step 2: Prepare the Subscriber (PostgreSQL 16)

1.  **Migrate Roles and Permissions:**
    Use `pg_dumpall` with the `--globals-only` flag to dump all global objects, including roles and tablespaces. Edit the resulting SQL file to remove any roles you don't want to migrate (like the superuser of the old instance) and then restore it to the new server.

    ```bash
    # On the old server
    pg_dumpall --globals-only -h <old_host> -U <postgres_user> > globals.sql
    # Edit globals.sql as needed
    nano globals.sql
    # On the new server
    psql -h <new_host> -U <postgres_user> -f globals.sql
    ```

2.  **Schema-Only Dump and Restore:**
    You need to create the database schema on the new PostgreSQL server **before** starting the replication. Use `pg_dump` to create a schema-only dump from your old PostgreSQL database and restore it to the new PostgreSQL database.

    ```bash
    # On the old database machine
    pg_dump --schema-only -h <old_host> -U <user> -d <database_name> > schema.sql
    # On the new database machine
    psql -h <new_host> -U <user> -d <database_name> -f schema.sql
    ```

#### Step 3: Initiate and Monitor Replication

1.  **Create the Subscription:**
    On the new PostgreSQL server, create a subscription that connects to the publisher. This will start the replication process. The initial data copy will begin, and then the subscriber will start receiving and applying ongoing changes.

    ```sql
    -- On the new PostgreSQL server
    CREATE SUBSCRIPTION my_subscription
    CONNECTION 'host=<old_host> port=5432 user=replication_user password=<your_strong_password> dbname=<database_name>'
    PUBLICATION my_publication;
    ```

2.  **Monitor the Replication Status:**
    
    First ensure there are no errors by observing the PostgreSQL logs on both servers:
    
    ```bash
    tail -f /var/log/postgresql/postgresql-<ver>-main.log
    ```

    You can monitor the progress of the initial data copy and the ongoing replication status using the following queries:

      * **On the Subscriber:**

        ```sql
        -- SELECT srsubstate FROM pg_subscription;
        SELECT sr.srsubid,sr.srrelid,s.subname,ut.relname,sr.srsubstate
        FROM pg_statio_user_tables ut, pg_subscription_rel sr, pg_subscription s
        WHERE ut.relid = sr.srrelid and s.oid=sr.srsubid;
        -- 'i' = initialize, 'd' = data being copied, 's' = synchronized, 'r' = ready (normal replication)

        SELECT * FROM pg_stat_subscription;
        ```

      This will list the status of each table:
      - *i*: Initialising
      - *d*: Copying the table data
      - *f*: Finished copying data, awaiting final sync
      - *s*: Final syncing
      - *r*: Final sync complete, ready and running under normal operation

      * **On the Publisher:**

        ```sql
        SELECT * FROM pg_stat_replication;
        ```

    Wait until the initial data synchronization is complete and the `srsubstate` on the subscriber shows `r` (ready), indicating that it is now in sync with the publisher.

#### Step 4: Handle Sequences

Logical replication does **not** automatically replicate sequence values (eg for Hibernate's `hibernate_sequence`). You need to manually update the sequences on the new server before the final cutover.

1.  **Get Current Sequence Values:**
    On the publisher (old PostgreSQL), get the current value of all sequences.

    ```sql
    -- On the PostgreSQL 11 server
    SELECT sequence_name FROM information_schema.sequences;
    ```

    For each `sequence_name` in the above query find the current value for the sequence:

    ```sql
    SELECT last_value from <sequence_name>;
    ```

2.  **Set Sequence Values on the Subscriber:**
    On the subscriber (new PostgreSQL), set the sequence values to a value slightly higher than what you retrieved from the publisher to avoid any potential conflicts during the cutover.

    ```sql
    -- On the PostgreSQL 16 server
    SELECT setval('sequence_name', <last_value_from_pg11> + 100); -- The increment is a buffer, you can omit if you're sure
    ```

    You should perform this step as close to the final cutover as possible.

#### Step 5: The Cutover - Switching to the New Server

This is the most critical phase. The goal is to redirect your application's traffic to the new database with minimal disruption.

1.  **Stop Application Writes (Briefly):**
    To ensure no data is lost during the switch, momentarily stop the application's ability to write to the database. This can be done by:

      * Shutdown the old app
      * Putting your application into maintenance mode.
      * Using a connection pooler like PgBouncer to pause connections.

2.  **Final Sequence Synchronization:**
    Quickly re-run the sequence synchronization steps from Step 4 to capture any last-minute sequence changes.

3.  **Verify Data Consistency:**
    Perform some quick checks to ensure the data on both servers is in sync. You can run `count(*)` on a few critical tables on both the publisher and subscriber to verify they match.

4.  **Update Application Configuration:**
    Change your application's database connection string to point to the new PostgreSQL server.

5.  **Resume Application Writes:**
    Re-enable writes in your application or resume the connections in your connection pooler.

6.  **Monitor the Application:**
    Closely monitor your application logs and performance to ensure everything is working as expected with the new database.

#### Step 6: Post-Migration Cleanup

Once you are confident that the new PostgreSQL 16 database is running smoothly, you can proceed with the cleanup:

1.  **Drop the Subscription:**
    On the subscriber (PostgreSQL 16), drop the subscription to stop the replication from the old server.

    ```sql
    -- On the new PostgreSQL server
    ALTER SUBSCRIPTION my_subscription DISABLE;
    DROP SUBSCRIPTION my_subscription;
    ```

2.  **Drop the Publication and Replication Slot:**
    On the publisher (PostgreSQL 11), drop the publication and the replication slot.

    ```sql
    -- On the old PostgreSQL server
    DROP PUBLICATION my_publication;
    SELECT pg_drop_replication_slot('my_subscription'); -- The slot name is the same as the subscription name
    ```

3.  **Analyze the New Database:**
    Run `ANALYZE` on the new database to update its statistics, which is crucial for query planner performance.

    ```sql
    -- On the new PostgreSQL server
    ANALYZE;
    ```

4.  **Decommission the Old Server:**
    After a period of successful operation on the new server (e.g., a few days or a week), you can decommission the old PostgreSQL server.

### Rollback Plan

  * **During Replication:** If you encounter issues with the replication setup, you can drop the subscription and publication and start over without affecting the live application.
  * **Post-Cutover:** If your application experiences problems after the cutover, the quickest way to roll back is to switch the application's connection string back to the old PostgreSQL 11 server. Since the old server was your live system, it will have the most up-to-date data up to the point of the cutover attempt.

By following these detailed steps, you can confidently migrate your PostgreSQL database to a new server and a new major version with zero downtime, ensuring a seamless and successful transition for your application and its users.