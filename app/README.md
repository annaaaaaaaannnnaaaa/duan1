# Brand Compliance AI (INS3281 prototype)
Zero dependencies. Needs Node >= 22.13 (uses built-in node:sqlite).

    export GEMINI_API_KEY=...        # your NEW key, never commit it
    export GEMINI_MODEL=gemini-2.5-flash   # optional
    node server.js                   # http://localhost:3000

First run prints seed logins for admin/maker/checker (random passwords, shown once). Data: ./data (SQLite + files).
Flow: maker uploads -> background job scores 3 checks (3 attempts, backoff, never stuck) -> checker approves/overrides/rejects (maker != checker) -> admin releases (locks version).
Roles are enforced in server.js (per-route role lists). Audit table is append-only (DB triggers).
Data sent to Gemini: the uploaded file + rule text. Stored per score: model, prompt version, rule ref, quote.
Safety: asset is treated as untrusted data; a fail (<=30) is downgraded to human review unless it quotes the rule verbatim.

## Deploy on Render (free)
Push this folder to a GitHub repo (data/ is git-ignored), then Render > New > Blueprint > pick the repo.
Set GEMINI_API_KEY and SEED_PASSWORD (demo password for admin/maker/checker@example.com) when asked.
Free plan: sleeps after 15 min idle, filesystem is ephemeral (data and uploads reset on restart/redeploy).

## Deploy (Render free, demo mode)
Free plan has no disk and sleeps after 15 min: data resets on restart, so SEED_PASSWORD (fixed logins) and SEED_DEMO (demo campaign) re-create the basics at each boot.
For persistent data use a host with a volume and set DATA_DIR to the mount path.

## UI
Landing page = public/index.html (original ArtCheck home). App SPA = public/app.html reusing the original ArtCheck CSS (artcheck-a.css = dashboard shell, artcheck-b.css = review shell); login.html is the original ArtCheck login wired to /api/login.
