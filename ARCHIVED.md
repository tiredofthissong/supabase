# Archived — 2026-12-08

This project (a one-table Supabase LMS demo built 2026-02-15) is retired.

- The Supabase project behind it (`gilvijxmudywgcaslfxz.supabase.co`) and its
  API key have been/are being revoked by Bromo directly in the Supabase
  dashboard — not from this repo.
- The repo itself is kept, archived (read-only) rather than deleted, per the
  "archive, don't delete" rule in `claude-rules/AGENTS.md`.
- Nothing in this repo's history was rewritten. The old hardcoded key in
  `CLAUDE.md`, `test_supabase.py`, and `dashboard_test.py` is left as-is in
  history; it is inert once the key is revoked at Supabase.
- The nightly `.github/workflows/update_dashboard.yml` Action will keep
  trying to run against the dead project; expect it to fail going forward.
  Disable or delete that workflow file if you don't want the failure emails.
