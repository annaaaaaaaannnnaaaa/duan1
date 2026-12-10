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

## Accounts and registration
- Users can register with their name, email address, and password from `login.html?mode=register`.
- Public registration always creates the `maker` role. The role is assigned on the server; a registration request cannot choose `admin` or `checker`.
- Passwords are stored as salted scrypt hashes. Duplicate email addresses are rejected.
- Users can update their display name and sign-in email from **My account**. Role changes remain administrator-only.
- The email is format-validated and used as the sign-in identifier. New registrations require a one-time email code. Configure SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS and SMTP_FROM in the deployment environment. OTPs expire after five minutes, allow five attempts, and resend is limited to once per minute. Login does not require OTP.
- Existing seeded admin/maker/checker accounts are preserved; use the profile page to replace placeholder names/emails after signing in.

## UI
Landing page = public/index.html (original ArtCheck home). App SPA = public/app.html reusing the original ArtCheck CSS (artcheck-a.css = dashboard shell, artcheck-b.css = review shell); login.html supports both sign-in and self-registration.


## Email OTP configuration
Set these environment variables on Render (or locally) using a mailbox/provider SMTP account:
- `SMTP_HOST` (for example, your provider SMTP hostname)
- `SMTP_PORT` (`465` for implicit TLS or `587` for STARTTLS)
- `SMTP_USER` and `SMTP_PASS` (SMTP credentials / app password)
- `SMTP_FROM` (verified sender address, e.g. `ArtCheck <verified-sender@example.com>`)
Never commit SMTP credentials. Registration will remain unavailable until SMTP is configured; existing accounts can still sign in. OTP is registration-only.

## Access control and review UI
- Audit Trail page and API are Admin-only. Per-version audit history is returned only to Admin.
- Review & Approval uses the same ArtCheck dashboard shell as the other pages while retaining the Queue / Preview / Decision layout.
