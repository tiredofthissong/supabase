<!-- BEGIN claude-rules/AGENTS.md#saving (managed by claude-rules/scripts/install-mac.sh; edit the source, not this block) -->
## Saving: never overwrite, archive everything
Why: sessions saved old copies over newer work, and a HANDOFF entry vanished twice. Every save keeps what was there.
- Never overwrite blindly. Read a file right before changing it and save against the version you read: `if_version` in hub-mcp and in Claude's memory; in git, pull first and commit on top. If it changed since, read it again, merge both sets of changes, and save again.
- Never force-push, reset a shared branch, or rewrite history. If a save would drop someone else's change, stop and tell me.
- Prefer small edits and appends over rewriting a whole file.
- Archive, don't delete. Text taken out of a file moves to an archive file (like HANDOFF-archive.md) or stays in version history, and the change is logged. Git history and OneDrive version history are the archive; nothing is purged.
- Guards back this up: a git pre-push hook on every machine (claude-rules/scripts/git-hooks), Claude Code deny rules, and a history-guard Action in every repo that saves an archive branch if history is ever rewritten. Never bypass or switch them off (`--no-verify`, changing `core.hooksPath`); if one blocks you, stop and tell me. Every new project gets them: run `install-mac.sh --project <folder>`.

Full shared rules: claude-rules/AGENTS.md (private). Guards: claude-rules/scripts/git-hooks/pre-push and this repo's .github/workflows/history-guard.yml.

<!-- END claude-rules/AGENTS.md#saving -->

# Supabase LMS Platform

**Project:** Lightweight Learning Management System  
**Stack:** Supabase (PostgreSQL) + Python + Plotly  
**Location:** `~/Desktop/bootcamp/platforms/supabase-lms/`

---

## Supabase Credentials

- **Project URL:** `https://gilvijxmudywgcaslfxz.supabase.co`
- **Public API Key:** `sb_publishable_3QYyHIXrfZJb5s-DBjnrDg_qSDRVBRd`
- **Dashboard:** [supabase.com/dashboard](https://supabase.com/dashboard)

---

## Database Schema

### `courses` Table
```sql
CREATE TABLE courses (
  id SERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

**Current Data:**
- 1 course: "Python for L&D Automation"

---

## Files

### `test_supabase.py`
Tests database connection by inserting a course record.

**Run:**
```bash
python3 test_supabase.py
```

### `dashboard_test.py`
Fetches all courses from database and generates Plotly bar chart.

**Run:**
```bash
python3 dashboard_test.py
open course_dashboard.html
```

### `course_dashboard.html`
Interactive Plotly visualization (auto-generated, don't edit manually).

---

## Quick Commands

**Insert new course:**
```python
from supabase import create_client

url = "https://gilvijxmudywgcaslfxz.supabase.co"
key = "sb_publishable_3QYyHIXrfZJb5s-DBjnrDg_qSDRVBRd"
supabase = create_client(url, key)

supabase.table("courses").insert({"title": "Course Name Here"}).execute()
```

**Query all courses:**
```python
response = supabase.table("courses").select("*").execute()
courses = response.data
```

---

## Session History

### 2026-02-15: Initial Setup
- Created Supabase account + project
- Built `courses` table
- Installed `pip3 install supabase plotly`
- Tested insert/query round-trip
- Generated first dashboard

---

## Next Steps (Options)

**A) Expand Schema:**
- Add `users` table (email, role, created_at)
- Add `user_progress` table (user_id, course_id, completion_%)
- Add `analytics` table (session_data, quiz_scores)

**B) Build Multi-Page Dashboard:**
- Course catalog view
- Learner progress tracking
- Completion rate analytics

**C) GitHub Actions Integration:**
- Automate nightly dashboard refresh
- Push updated HTML to GitHub Pages

**D) Add Authentication:**
- Supabase Auth setup
- Row-level security (users see only their data)
- Login/logout UI

---

## Troubleshooting

**SSL Warning (harmless):**
```
NotOpenSSLWarning: urllib3 v2 only supports OpenSSL 1.1.1+
```
This is due to macOS LibreSSL version — doesn't affect functionality.

**Command not found: pip**
Use `pip3` instead (Python 3.9.6 installed).
