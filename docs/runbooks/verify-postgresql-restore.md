---
id: hivemind-postgresql-restore-checks
title: Verify a restored Hivemind PostgreSQL database
kind: sop
related:
  - postgresql-longhorn-recovery
---

# Verify a restored Hivemind PostgreSQL database

Use the shared PostgreSQL recovery plan listed under **BCPs → Referenced**
in [RUNBOOKS.md](../../RUNBOOKS.md) to select a backup and restore it to an
isolated PostgreSQL instance. The production source is the `postgres`
Deployment in the `hivemind` namespace. Follow its PVC to the actual volume
before selecting a backup.

Connect only to the restored database. Check the major version and run:

```sql
BEGIN READ ONLY;
SELECT current_database(),
       current_setting('server_version'),
       to_regclass('public.wiki_pages') IS NOT NULL AS wiki_pages_present,
       to_regclass('public.quotes') IS NOT NULL AS quotes_present,
       to_regclass('public.guild_members') IS NOT NULL AS guild_members_present,
       EXISTS (SELECT FROM pg_extension WHERE extname = 'vector') AS vector_present,
       EXISTS (SELECT FROM pg_extension WHERE extname = 'pg_gembed') AS pg_gembed_present;
ROLLBACK;
```

Compare the schema and extension versions with those expected at the backup
time. Agree on data checks with the service owner. Do not print wiki text,
quotes, or guild data. Do not run migrations to make a drill pass and do not
start the Discord bot against the restored copy.

Record the recovery point and checks before removing the temporary resources.
These checks do not approve a production cutover.
