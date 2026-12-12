# Manual real-user UI fixture

Use these privileged SQL Editor scripts to test with three real Google-authenticated users. They bypass `public.set_availability` to preserve predictable ranges.

Before running either script, set the three email placeholders and inclusive JST `start_date` / `end_date`. Each user must have logged in once, have an enabled allowlist entry and have a profile with a non-empty nickname.

1. Run [real_google_ui_fixture.sql](real_google_ui_fixture.sql). It aborts for unresolved users, invalid date ranges, or existing non-fixture slots for the selected users and dates.
2. Run [cleanup_real_google_ui_fixture.sql](cleanup_real_google_ui_fixture.sql) separately. It reports and deletes only the deterministic fixture rows.

Both scripts leave authentication users and profiles untouched.
