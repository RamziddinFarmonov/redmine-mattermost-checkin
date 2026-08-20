# Automated Redmine Check-In Broadcaster

An n8n workflow that automatically posts department check-in summaries to Mattermost, based on Redmine activity. Replaces manual 5 PM / 8 PM / EOD check-ins with an automated digest pulled directly from Redmine.

## How it works

```
Schedule Trigger (5 PM / 8 PM / EOD)
        │
        ├── Fetch issues updated since last run (Redmine REST API, paginated)
        ├── Fetch time entries created since last run (Redmine REST API, paginated)
        │
        ▼
Filter to real activity only
(status change / % done change / note added / time logged)
        │
        ▼
Resolve each item's top-level department
(walks up the Redmine project parent chain)
        │
        ▼
Map department → Mattermost webhook URL
        │
        ▼
Group all activity by department → ONE message per department
        │
        ▼
POST to Mattermost via Incoming Webhook
        │
        ▼
Save "last run" timestamp (so the next run picks up where this one left off)
```

Departments with no activity in a given run send no message.

## Prerequisites

- Docker and Docker Compose installed
- A Redmine instance reachable from the n8n container, with an admin-generated API key
- A Mattermost workspace with Incoming Webhooks enabled for each department channel

## Setup

1. Copy `.env.example` to `.env` and fill in real values:
   ```bash
   cp .env.example .env
   ```
2. Start the stack:
   ```bash
   docker compose up -d
   ```
3. In n8n (`http://localhost:5678`), import the workflow JSON.
4. Create a **Redmine API Key** credential (Header Auth: `X-Redmine-API-Key`).
   Credentials are **not** included in the exported workflow JSON (n8n strips them on export for security), so this step must be repeated on every fresh import. Attach the credential to all four Redmine-calling nodes: `HTTP Request` (issues), `HTTP Request1` (issue detail/journals), `Fetch Time Entries`, and `Fetch All Projects`.
5. Activate the workflow.

## Updating the department → channel mapping

Adding or changing a department does **not** require touching the message-formatting logic — only two places:

1. **`.env`** — add the new webhook URL:
   ```
   MATTERMOST_WEBHOOK_SALES=http://mattermost:8065/hooks/xxxxxxxxxxxx
   ```
2. **`Map to Channel` node** — add one line to the `channelMap` object:
   ```javascript
   const channelMap = {
     "Engineering": $env.MATTERMOST_WEBHOOK_ENGINEERING,
     "Sales": $env.MATTERMOST_WEBHOOK_SALES,   // new line
   };
   ```
3. Recreate the n8n container so it picks up the new environment variable:
   ```bash
   docker compose up -d --force-recreate n8n
   ```

The department name must exactly match the name of the top-level (no-parent) Redmine project.

**Note:** `.env` is git-ignored on purpose — it contains real webhook URLs (secrets). Never commit it. `.env.example` shows which variables are needed, without real values.

## Changing the schedule

Open the **Schedule Trigger** node and edit the cron times (default: 5:00 PM, 8:00 PM, 11:00 PM — team's local timezone).

## If a run fails

- Go to n8n → **Executions** and open the failed run.
- Failures are caught per department by the `Post to Mattermost` node's error output → logged by the `Log Error` node, so one department's webhook failure does not block other departments.
- If the Redmine API itself is unreachable, the whole run will show as failed in the Executions list — check the Redmine container is up (`docker compose ps`).
- The `Get Last Run Time` / `Save Last Run Time` nodes ensure a failed run does not advance the "last run" timestamp incorrectly — check their output on the failed execution if you suspect a duplicate or gap in reporting.

## Known limitations

- **Pagination:** if a single check-in window has more than 100 changed issues or more than 100 time entries in one department, only the first 100 are fetched. A `console.warn` is logged in that run's execution (`Check Pagination Safety` / `Check Time Entry Pagination Safety` nodes) so this is never silent — but it is not yet fully paginated. Given current team size this is very unlikely to be hit; revisit if the team grows significantly.
- **Standalone projects with no department mapping** are currently skipped silently in `Group by Department` (their `mappingError` is set but no notification is sent). Decision on default channel vs. explicit log is still pending stakeholder input (see spec §6, open question #3).
- **`Merge` node (combineAll mode):** the node that attaches the full project list to each activity item relies on `Fetch All Projects` always returning exactly one item (the whole `/projects.json` response as a single object). This works today because that endpoint isn't paginated in this workflow. If `Fetch All Projects` is ever changed to return multiple items (e.g. if pagination is added there too), this `Merge` node's combineAll mode will produce a cartesian product (every project-page item combined with every activity item), duplicating data. If that endpoint is ever paginated, this node needs to change to a proper aggregate/merge-by-key instead of combineAll.

## Deliverables checklist

- [x] Exported n8n workflow JSON (credentials excluded, webhook URLs parameterized via `.env`)
- [x] Department → Mattermost webhook mapping (documented above, not hardcoded)
- [x] This README