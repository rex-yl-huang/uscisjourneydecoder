# USCIS Journey Decoder

A static web app for inspecting USCIS `myAccount` case API JSON snapshots, decoding event codes, detecting synthetic silent timestamp updates, tracking diffs over time, and syncing privately across devices via Google Drive—with **no build step**, **no backend**, and **zero pre-loaded personal data**. `index.html` uses the pinned UI libraries in `vendor/`.

## Privacy & Security Guarantee

* **GitHub never sees your case data:** GitHub Pages serves the static app files only. Case JSON, local vault passphrase, OAuth tokens, and Google Drive backups (`drive.appdata`) **never touch GitHub** and stay in your browser and your private Google account.
* **Encrypted local vault:** On first use, create a required local passphrase. Cases and Change History are encrypted in browser storage with Web Crypto (`PBKDF2-SHA256` + `AES-GCM 256-bit`); the passphrase is never stored or sent. Existing plaintext browser records are migrated only after the encrypted vault is successfully written. The app locks on page reload and after 15 minutes of inactivity, clears case data from the UI, and requires the passphrase to unlock again. The passphrase cannot be recovered; keep a separate encrypted backup.
* **Client-side processing:** All pasted or uploaded JSON payloads are parsed strictly inside your browser. If browser storage or Web Crypto is unavailable, the app reports that limitation instead of claiming the vault is saved.
* **Third-party script boundary:** Tailwind and Lucide are pinned, self-hosted files in `vendor/`. Google Identity Services remains a Google-hosted dependency for Drive OAuth and is loaded only after the vault is unlocked and Drive sync is configured or requested. Google Drive sync still uses your existing OAuth Client ID and private App Data folder.
* **Applicant name handling:** When present in the imported case JSON, the applicant name is extracted into a dedicated case label and saved with that case in browser storage, manual backups, and optional Google Drive sync. Other recognized personal-name fields (including representative, petitioner, beneficiary, and event-level names) are stripped recursively. Backups can contain applicant names; enable AES-GCM encryption before exporting or syncing if you want that data encrypted client-side.
* **Clean empty default:** Ships with zero real cases. Click **Load Sample Demo Data** to preview the UI using clearly fictional placeholders (`IOE0000000001` and `IOE0000000002`).
* **Optional backup encryption:** In **Sync & Backup**, entering a separate passphrase encrypts exported and Drive backups before downloading or uploading. This is independent of the required local vault passphrase.

## Option 1 (Recommended): Deploy to GitHub Pages

1. **Create a public GitHub repository** (e.g., `uscis-journey-decoder`). Public is required for free GitHub Pages on personal accounts—your repo holds only the empty, PII-free app files.
2. **Upload `index.html`, `README.md`, and the entire `vendor/` folder** to the root of the **`main`** branch (**Add file → Upload files** in the GitHub web UI, or `git push`).
3. **Enable GitHub Pages:**
   * Open your repository's **Settings** tab.
   * In the left sidebar, click **Pages**.
   * Under **Build and deployment → Source**, choose **Deploy from a branch**.
   * Select Branch: **`main`** and Folder: **`/ (root)`**, then click **Save**.
4. **Open your live dashboard:** After \~1 minute, visit `https://<your-username>.github.io/<repo-name>/`. No build step, bundler, or environment variables are needed.

## Option 2: Set Up Private Google Drive Sync & Cross-Device Auto-Retrieve (`drive.appdata`)

Drive Sync stores a single `uscis-case-tracker-backup.json` file inside your account's hidden **App Data folder** (`https://www.googleapis.com/auth/drive.appdata`), accessible only to your signed-in Google account and never public.

1. **Create a Google Cloud project:** Go to [Google Cloud Console](https://console.cloud.google.com/) and create a project (e.g., `uscis-journey-decoder-sync`).
2. **Enable the Google Drive API:** Under **APIs & Services → Library**, search for **Google Drive API** and click **Enable**.
3. **Configure the OAuth Consent Screen:** Under **APIs & Services → OAuth consent screen**, choose **External** (or Internal for Workspace), add a basic app name and your email, add the scope `https://www.googleapis.com/auth/drive.appdata`, and add your Google account under **Test users** while in Testing mode.
4. **Create an OAuth 2.0 Web Client ID:**
   * Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID**.
   * Select **Application type: Web application**.
   * Open **Sync & Backup** in your deployed dashboard and click **Copy Origin**.
   * Paste that exact origin—e.g., `https://<your-username>.github.io`—under **Authorized JavaScript origins**. **Do NOT include a trailing slash (`/`) or the repository path (`/<repo-name>/`).**
   * Copy the generated **Client ID** (ends in `.apps.googleusercontent.com`).
5. **Connect in the dashboard:** Unlock your local vault, click **Sync & Backup**, paste your **Client ID**, click **Save ID**, and click **Connect Google Drive**. No client secret is ever needed or stored.
6. **Live Status, Auto-Retrieve & Expiry Alerts:**
   * **Header Status Badge:** Shows `Drive: Not Configured`, `Drive: Syncing...`, `Drive: Connected (~XXm)`, `Drive: Expiring Soon (~Xm)`, or `Drive: Session Expired` in both **Modern View** and **Classic View**. Clicking it opens **Sync & Backup**.
   * **Silent Check & Auto-Retrieve after Unlock:** When a Client ID is saved, unlocking the local vault attempts a silent token check (`prompt: ''`) with no popup dialog. If valid, it fetches `uscis-case-tracker-backup.json` from `drive.appdata` and cleanly merges newer snapshots and distinct Change History entries. Encrypted backups pause in memory with an inline **Unlock Drive Backup** passphrase prompt (never storing your passphrase).
   * **Token Expiry Reminder:** A lightweight timer and `visibilitychange` listener track exact token expiry (`expires_in`). When `< 5 min` remain, expired, or Drive returns HTTP `401`, a non-blocking **Drive Login Expired** banner offers one-click **Reconnect Drive** or **Dismiss** (no browser Notification popups are requested on load).

## One-Click USCIS Refresh Workflow

1. **Sign in to myUSCIS** directly at `https://myaccount.uscis.gov/sign-in` in your browser. This dashboard **never sees, requests, or stores your USCIS credentials**.
2. Click **Refresh from USCIS** on any case card, table row, or inside the Case Detail Drawer (or use the **Quick Receipt Fetch** input inside **Import / Compare JSON**) to open `https://my.uscis.gov/account/case-service/api/cases/<RECEIPT>` in a new tab using your already-logged-in session.
3. Copy the JSON from that tab, paste (`Ctrl/Cmd+V`) or upload it into **Import / Compare JSON** to retain the applicant name as a case label, strip other PII name fields, and compute the diff. Case snapshots are validated before saving: every case must include a receipt number and an `events` array, and supplied collection fields must have the expected array/object shape. **Change History** records changes to case metadata, event fields, flags, notices, documents, RFEs, addendums, and concurrent cases; identical re-imports are omitted.

## Features & Visual Modes

* **Total Days in Progress:** Every Case Card, overview table row, Case Detail Drawer header, and exported PNG displays elapsed days from submission date to today (open cases) or to `updatedAtTimestamp` (closed cases).
* **Time Between Each Event:** The latest-first Event Timeline shows the exact human-readable gap between consecutive events (`51 days later`, `3h 49m later`, `17m later`, `4s later`, or `Same moment`), counting synthetic `SILENT UPDATE` entries.
* **Inspectable Snapshot Details:** The Case Detail Drawer exposes expandable JSON details for documents, evidence requests/RFEs, addendums, and concurrent cases. Change History shows added and removed records, changed case fields, and the specific fields modified on matched events. Unknown event codes remain conservatively labeled, with sanitized raw event fields available for inspection.
* **Applicant Labels:** Applicant names appear with receipt numbers across case cards, the overview table, activity feed, case drawer, import preview, and Change History; case search includes names. If a payload has no name, add or edit the label from the Case Detail Drawer. The optional shareable PNG masks applicant names and receipt numbers by default, with separate controls for revealing each.
* **Case Grouping:** In the All Cases view, use **Group by** to group the cards and overview table by applicant (across form types) or by case type (across applicants). Cases without applicant names or form types are kept in their own group.
* **Modern View / Classic View Toggle:** Switch between the crisp light-slate **Modern View** (default) and a high-contrast neutral-grey **Classic View** (`#0d0d0d` / `#d4d4d4`, larger terminal-style text, stronger borders and amber `#ffb000` silent updates) directly from the header.
* **Share Journey PNG (100% Client-Side):** Render a high-res PNG via pure HTML5 `<canvas>` with **4:5 Portrait** (`1080×1350`) or **1:1 Square** (`1080×1080`), **Modern Light**, **Modern Dark**, or **Classic View**, **Mask Receipt Number** (ON by default), **Include Silent Updates** (ON by default), **Download PNG**, and **Copy Image to Clipboard**.
* **Zero-Setup Manual Backup:** In **Sync & Backup**, click **Export Full Backup JSON** / **Import / Restore Backup JSON** (plain or AES-GCM encrypted) to back up manually without OAuth.

## Alternative / Caveats: Embedding in Google Sites

You can embed the deployed dashboard URL in Google Sites (**Insert → Embed → URL**). Pasting the raw `index.html` source is no longer supported because the app loads its pinned UI libraries from the adjacent `vendor/` files. Set the published Google Site to **Restricted** (shared only with your account) if you want it private. **Caveat:** Google Sites runs embedded pages inside a sandboxed `googleusercontent.com` iframe, which can block `localStorage` and Google OAuth popups. The dashboard detects restricted storage safely and permits session-only use with manual backup export/import—for persistent encrypted storage and seamless Drive auto-retrieve across devices, prefer **GitHub Pages** above.

## Disclaimer

This tool is **informational only and not legal advice**. Internal API event codes and silent timestamp touches do not guarantee approvals, denials, or processing timelines. Always verify official statuses, PDFs, and notices in **myUSCIS** and **Case Status Online**.