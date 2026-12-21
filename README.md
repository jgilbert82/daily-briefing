# Daily Briefing

A morning dashboard built each weekday at 06:00 Copenhagen time by a GitHub Action. `generate.py` pulls open tasks from Gilbert Data Hub, the next few days from Google Calendar and a few RSS headlines, asks Claude for a short written briefing, and publishes the finished page back to Gilbert Data Hub, which serves it.

---

## How it works

| Piece | Role |
|---|---|
| **GitHub Action** (`.github/workflows/daily-briefing.yml`) | Runs `python generate.py`. Nothing is committed back to the repo. |
| **Gilbert Data Hub** (task source) | `GET /api/tasks?open=1` for open tasks, `GET /api/picklists` for the client list. |
| **Gilbert Data Hub** (host) | `PUT /api/briefing` uploads the page; the hub serves it at `/`. Buttons on the page (Done, defer, edit, Refresh) post to the hub's `/app/api/...` endpoints. |
| **Google Calendar** | Work calendar for today + 2 days; family calendars for 7 days. |
| **Claude** | Writes the three-part briefing (`claude-sonnet-5-5`). If the API is down after retries, the page is published with a plain fallback summary. |
| **RSS** | BBC Business and Crystal Palace (BBC Sport). |

The page has a stats bar (Slipping, Today, Waiting, This Week, New since yesterday), the AI briefing, the work calendar, and two task views: **Focus** (default) and **By client**.

---

## Schedule

The workflow runs on weekdays at **04:00 and 05:00 UTC**. One of those is 06:00 in Copenhagen whatever the season (05:00 UTC in winter/CET, 04:00 UTC in summer/CEST); on the other, `generate.py` sees that the Copenhagen hour is not 6 and exits without doing anything. No cron edits are needed when the clocks change.

Runs started any other way always go ahead:

- **Manual:** Actions → Daily Briefing → Run workflow (`workflow_dispatch`).
- **Refresh button** on the page: the hub sends a `repository_dispatch` event of type `refresh-briefing`.

---

## Secrets

Add these under **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `GDH_API_URL` | Base URL of Gilbert Data Hub, no trailing slash. |
| `GDH_API_TOKEN` | Bearer token for the hub's API (reads tasks and picklists, uploads the page). |
| `ANTHROPIC_API_KEY` | Anthropic API key, from [console.anthropic.com](https://console.anthropic.com). |
| `GOOGLE_CREDENTIALS_JSON` | Google OAuth credentials with read-only Calendar access (see below). |
| `BRIEFING_CALENDARS` | One line of JSON with the calendar IDs: `{"work":"…","family":"…","tania":"…","personal":"…"}`. Kept as a secret so no addresses live in this public repo. |

### Getting `GOOGLE_CREDENTIALS_JSON`

1. In [Google Cloud Console](https://console.cloud.google.com), enable the **Google Calendar API** for a project and create an **OAuth client ID** of type **Desktop app**.
2. Put its `client_id` and `client_secret` into `get_token.py`, then run it once on your own machine:

   ```bash
   pip install google-auth-oauthlib
   python get_token.py
   ```

3. Sign in when the browser opens and paste the printed JSON into the secret. Don't commit the edited `get_token.py`.

---

## Preview without publishing

`--dry-run` (or `DRY_RUN=1`) does everything except the upload: it still fetches tasks, calendar and news and calls Claude, then writes `index.html` locally and stops.

```bash
pip install requests anthropic google-auth google-auth-httplib2 google-api-python-client
```

```bash
python generate.py --dry-run
```

It needs the same environment variables as the Action (the secrets above). Open `index.html` in a browser to check the result; its buttons only work on the hub.
