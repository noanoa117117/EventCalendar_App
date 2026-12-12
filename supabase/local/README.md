# Local Docker fixture

Use these scripts only with local Supabase Docker. They create three dummy users and nine availability slots.

Confirm the localhost database and port with `npx supabase status`. The SQL guard requires the explicit session marker because PostgreSQL sees the internal port, not the host port.

```sh
PGOPTIONS='-c app.supabase_local_fixture=true' \
  psql 'postgresql://postgres:postgres@127.0.0.1:54322/postgres' \
  -v ON_ERROR_STOP=1 -f supabase/local/fixture.sql
```

If `psql` is unavailable on the host, run it in Docker:

```sh
docker cp supabase/local/fixture.sql supabase_db_EventCalendar_App:/tmp/eventcalendar-fixture.sql
docker exec -e PGOPTIONS='-c app.supabase_local_fixture=true' \
  supabase_db_EventCalendar_App \
  psql -U postgres -d postgres -v ON_ERROR_STOP=1 -f /tmp/eventcalendar-fixture.sql
```

Each fixture user can sign in locally with its email and the password
`local-fixture-password`. Re-running `fixture.sql` is safe and replaces only
the fixture's fixed slot IDs. To remove the fixture without touching other
local data, run:

```sh
PGOPTIONS='-c app.supabase_local_fixture=true' \
  psql 'postgresql://postgres:postgres@127.0.0.1:54322/postgres' \
  -v ON_ERROR_STOP=1 -f supabase/local/cleanup.sql
```

For Docker cleanup, substitute `cleanup.sql` for `fixture.sql` in the source and container paths of both Docker commands.
`npx supabase db reset` resets the local database, including its migrations and seeds. Fixture loading is manual.
