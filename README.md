# My Farm Ledger — final deployment package

This package contains the installable web app (PWA), Node.js backend, SQLite database setup, version-checked cloud synchronisation, owner-only conflict review with email OTP, farm chat, weather proxy, and an optional agricultural AI endpoint.

## What is included

- Responsive website / installable PWA with offline local records.
- Owner registration and worker registration using a farm invitation code.
- Password hashing, signed sessions, request limits, security headers.
- Shared cloud farm snapshot with a version number. A stale device cannot silently overwrite a newer cloud snapshot.
- Conflict records are retained. The owner can review conflicts from the **Conflicts** button and choose whether to keep the cloud copy or use the submitted copy. Resolving requires a six-digit one-time code sent to the owner's registered email address.
- Weather forecast proxy using Open-Meteo.
- Agricultural AI API endpoint, enabled only when `OPENAI_API_KEY` is configured.
- Farm chat scoped to the same farm. This is not yet a global public chat directory.
- Offline ledger, livestock, crops/projects, calendar, health, inventory, profile, reports and backups.

## Important limitations — read before real use

1. **This is deployable source code, not a live hosted service.** You must create the hosting and email-provider accounts and deploy it. No credentials are embedded in the package.
2. **Email OTP is implemented; SMS and trusted-device approval are not yet enabled.** Email OTP requires SMTP settings. Do not resolve conflicts unless the code arrives at the owner's registered email. Phone verification can be added after a verified SMS provider is configured.
3. Cloud synchronisation protects against silent whole-snapshot overwrites by detecting stale versions. It does not yet merge individual records automatically. If a conflict happens, the owner must review it. Always keep regular backups.
4. Outbreak monitoring currently provides links to official online sources, not an automatic verified outbreak feed. Direct official sources include WOAH WAHIS (`https://wahis.woah.org/`), FAO EMPRES-i (`https://data.apps.fao.org/static/sites/empres-i/about.html`), and Uganda MAAIF (`https://www.agriculture.go.ug/department-of-animal-health/`). A scheduled source-specific ingestion service must be added before claiming automatic district-level outbreak alerts.
5. Weather forecasts are online, but background push alerts require a separate push-notification subscription and scheduled job.
6. The AI endpoint is not a substitute for a veterinarian or agricultural extension officer. AI output is not itself an official disease report or vaccine approval.
7. The current community chat is farm-scoped. A global farmer directory, public rooms, moderation, reporting and blocking need further development.
8. Before real production use, test backups and restoration, review privacy and security, and verify the hosting provider's persistent storage. Never store `.env`, email passwords, database files, or AI keys in GitHub.

## All setup steps in one place

### Step 1 — Create a GitHub account

1. Open `https://github.com/` in your browser and choose **Sign up**.
2. Register using an email address you can access, verify the email, and enable two-factor authentication.
3. Create a new **private** repository named `my-farm-ledger`. Do not upload `.env` or secrets.
4. Upload the contents of this package to the repository root. Include `index.html`, `server.js`, `package.json`, `package-lock.json` if generated, `manifest.webmanifest`, `sw.js`, `icon.svg`, `render.yaml`, `.gitignore`, and `README.md`.

### Step 2 — Create hosting

Recommended simple route: Render or another Node.js host that supports a persistent disk.

1. Create an account at `https://render.com/`.
2. Connect your GitHub account and select the private `my-farm-ledger` repository.
3. Create a **Web Service**. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
4. Attach a persistent disk mounted at `/var/data`. Set `DATA_DIR=/var/data`. Do not rely on ephemeral local storage for the SQLite database.
5. Set the health check path to `/api/health` if the host provides that option.
6. Use HTTPS. Do not share the deployment URL with workers until the first owner account has been created.

`render.yaml` is included as a reference blueprint. Confirm the disk and pricing options in the host dashboard; persistent disks may require a paid plan.

### Step 3 — Set server environment variables

Set these in the hosting dashboard's Environment section. Generate a long random `JWT_SECRET` (at least 32 characters; preferably 48+ random bytes). Never use the example value.

Required:

- `NODE_ENV=production`
- `JWT_SECRET=<unique long random secret>`
- `DATA_DIR=/var/data`

For owner email verification codes, configure a real SMTP mailbox/provider:

- `SMTP_HOST=<provider SMTP host>`
- `SMTP_PORT=587` (use the provider's required port)
- `SMTP_SECURE=false` for STARTTLS on port 587; use `true` only if the provider requires implicit TLS, commonly port 465
- `SMTP_USER=<SMTP username>`
- `SMTP_PASS=<SMTP password or app password>`
- `SMTP_FROM=<verified sender name and email>`

Optional agricultural AI:

- `OPENAI_API_KEY=<secret key from your AI provider account>`
- `AI_MODEL=gpt-4.1-mini` (change only to a model available to your account)

Keep all secrets in the hosting dashboard, not in frontend code or a public repository. After saving environment settings, redeploy/restart the service.

### Step 4 — Create the owner account

1. Open the deployed HTTPS website.
2. Choose **Cloud account**.
3. Set API base URL to the deployed domain followed by `/api`, for example `https://your-service.onrender.com/api`.
4. Select **Create new owner account**, enter an email you control and a strong password (10+ characters), and enter the farm name.
5. Save the worker invitation code somewhere safe. Share it only with intended workers; rotate it when necessary.
6. Add a farm location in Profile/Settings and test the weather page.

### Step 5 — Worker setup

1. Each worker opens the same deployed website on their own device.
2. In Cloud account, select **Create worker account** and enter the owner's invitation code.
3. Workers should use unique passwords and never share the owner's login.
4. The present permission model separates owner and worker roles. Detailed per-module permissions still require further work; do not give workers access to sensitive records until permissions are reviewed for your farm.

### Step 6 — Conflict protection

- Each cloud save carries the version last downloaded by the device.
- If another device has saved a newer version, the server keeps the submitted copy in a conflict record and refuses to overwrite the latest cloud copy.
- The owner selects **Conflicts**, chooses a pending conflict, chooses which snapshot to keep, and enters the six-digit code emailed to the registered owner email.
- If no code arrives, check SMTP settings and spam/junk folders. Do not bypass verification. Keep a backup before approving `use submitted`, because it replaces the current cloud snapshot with that submitted copy.

### Step 7 — Add to phone and computer

- On Android Chrome, open the deployed HTTPS site, open the browser menu, and choose **Install app** or **Add to Home screen**.
- On a computer, open the same URL in Chrome or Edge and use the install icon or browser menu if offered.
- Sign in with the same account on both devices to access the same cloud farm.
- Offline local edits remain on that device until internet access returns. If a conflict is detected, sync pauses rather than overwriting newer cloud data.

### Step 8 — Backups and launch checks

Before entering important real data:

- Test owner registration and login.
- Test worker invitation and access.
- Test the app on two devices.
- Test conflict detection with two different browser/device sessions.
- Confirm the owner receives and enters an email OTP.
- Export a backup and restore it into a test profile.
- Restart/redeploy the server and confirm data remains present.
- Test weather with internet and offline behaviour.
- If enabling AI, check the server logs and verify that the key is not exposed to the browser.
- Keep an independent backup schedule.

## Local test

Requires Node.js 20 or newer.

1. Copy `.env.example` to `.env`.
2. Set `JWT_SECRET` to a random secret of at least 32 characters.
3. Configure SMTP if you want to test conflict approval.
4. Run `npm install`.
5. Run `npm start`.
6. Open `http://localhost:3000`.

## Online disease information

Use official information as the source of truth and show the source and report date to users. Initial links:

- WOAH WAHIS: `https://wahis.woah.org/`
- FAO EMPRES-i: `https://data.apps.fao.org/static/sites/empres-i/about.html`
- Uganda MAAIF Department of Animal Health: `https://www.agriculture.go.ug/department-of-animal-health/`
- FAO: `https://www.fao.org/`
- CABI: `https://www.cabi.org/`

Automatic collection, geographic matching, deduplication, scheduled checks, push notifications and confirmed/unverified outbreak status still need to be implemented against each source's supported API/feed and terms. Do not infer disease absence from a lack of reports.

## API summary

- `POST /api/auth/register` — create owner account and farm
- `POST /api/auth/worker-register` — create worker account using invitation code
- `POST /api/auth/login` / `GET /api/auth/me` — sign in / inspect session
- `GET /api/farm` / `POST /api/farm/invite` — farm details / rotate worker invitation code
- `GET /api/sync` / `PUT /api/sync` — read/write version-checked cloud snapshot
- `GET /api/sync/conflicts` — owner lists pending conflicts
- `POST /api/sync/conflicts/:id/challenge` — send owner email OTP
- `POST /api/sync/conflicts/:id/resolve` — owner resolves conflict with OTP
- `GET /api/chat` / `POST /api/chat` — farm chat
- `GET /api/weather?lat=...&lon=...` — seven-day weather forecast
- `POST /api/assistant` — optional AI advice (requires server key)
- `GET /api/health` — service health check
