# Publishia uptime

Checks the Publishia app and client shops every 5 minutes (`.github/workflows/uptime.yml`).
A failing run means a site is down; GitHub emails the repo owner.

- Sites: repository secret `UPTIME_SITES` (Settings → Secrets and variables → Actions), one per line: `<short name> <url>`.
- Run now: Actions → Uptime → Run workflow.
