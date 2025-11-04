# Project Million — Briefs

This repo holds a single JSON file, `daily_brief.json`, which your **Project Million — Desk v3** site fetches automatically.

## Easiest workflow (GitHub Raw URL)
1. Create this repo on GitHub (e.g., `project-million-briefs`).
2. Upload/commit these files. Keep **`daily_brief.json`** in the repo root.
3. Click the **Raw** button on `daily_brief.json` and copy the **raw URL**. It looks like:   `https://raw.githubusercontent.com/<user>/project-million-briefs/main/daily_brief.json`
4. Open your **Desk v3** site → paste that raw URL into **Brief URL** → **Save**.
5. Each morning, edit **`daily_brief.json`** in GitHub (mobile app or web). Your site will **auto-fetch** on load or when you hit **Refresh**.

> No servers, no secrets. The brief is just a public JSON file.

## JSON structure
See `briefs_schema.json` (also mirrored below). The key fields are:
- `market_mood` (status + note)
- `tickets` (IBKR-ready: type, limit, stop, target, notes)
- `alerts` (EXIT/REDUCE/RAISE_STOP)
- `open_positions` (entry, stop, last, shares, P&L)
- `equity_curve` for the mini chart

### Quick edit tip
- On GitHub web, open `daily_brief.json` → **Edit** → paste the new content (from your AI Investment Banker) → **Commit**.
- On mobile: use the GitHub app to edit the file the same way.

---

© Project Million — Briefs
