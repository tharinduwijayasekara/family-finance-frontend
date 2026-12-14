# Family Finance · Cash

A small installable web app (PWA) for recording **cash** spending on an Android phone. Each month is saved as a
CSV file (`2026-12.csv`) in a folder on the phone. A sync app copies that folder to the computer's `csv-inbox`,
and the Family Finance Laravel app imports it from there.

It is plain HTML and JavaScript: no build step and no server. Nothing leaves the phone except through your own sync app.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app (markup, styles, script) |
| `manifest.webmanifest` | Makes it installable ("Add to Home screen" / "Install app") |
| `sw.js` | Service worker: lets the app open offline |
| `icon-192.png`, `icon-512.png` | App icons |

## Use on the phone
1. Open the GitHub Pages URL in **Chrome on Android** (version 132 or newer), then use **⋮ → Add to Home screen → Install**.
2. Tap **Choose folder** and pick (or create) a folder, e.g. `Documents/CashEntries`. Allow the app to view and edit it.
3. Set up your sync app (e.g. Syncthing or FolderSync) to copy that folder to the computer's `csv-inbox` folder.
4. In **Settings** (gear icon), enter your name. It is written to the `member` column of new entries.

To add an entry, tap **+** and enter the amount, merchant and optional details. The date and time default to now.
Tap an entry to edit or delete it. Changing an entry's date to another month moves it to that month's file.

Android may ask you to **Allow access** to the folder again after the app has been closed for a while. That is the
browser's permission check; the folder and the entries are unchanged.

## CSV format (contract for the importer)
- One file per month, named `YYYY-MM.csv` from the entry's date. UTF-8, CRLF line endings, a header row, and
  RFC 4180 quoting (fields containing `,`, `"` or line breaks are quoted; `"` is doubled).
- **Each file is the full current state of that month.** Edits rewrite the row in place, and deletes remove it.
  The importer should upsert by `id` and treat an `id` that has disappeared from its month's file as deleted.

| Column | Example | Notes |
|---|---|---|
| `id` | `0313a5ea-edf2-4ef3-a449-1cb0cd2ff00f` | UUID. Never changes, even when the entry moves to another month |
| `date` | `2026-12-13 07:30:00` | When the money was spent, local time (Asia/Colombo) |
| `amount` | `1500.50` | Positive, 2 decimals, no thousands separators |
| `currency` | `LKR` | Always `LKR` for now |
| `merchant` | `Fish market` | Required |
| `details` | `Tuna, "fresh"` | Optional, may contain line breaks |
| `member` | `Me` | The name set in Settings on that phone (may be empty) |
| `created_at` | `2026-12-14 11:33:18` | Local time |
| `updated_at` | `2026-12-14 11:33:18` | Local time; changes on every edit |

Columns are matched by header name, so the importer should do the same rather than rely on their order.

## Hosting on GitHub Pages
Push to GitHub, then **Settings → Pages → Deploy from a branch → `main` / root**. The app uses relative paths,
so it works from `https://<user>.github.io/family-finance-frontend/`. After changing the list of cached files,
bump `VERSION` in `sw.js`.

## Running locally
The folder picker and service worker need `https` or `localhost`, so opening the file directly won't work:

```sh
python -m http.server 8000      # then open http://localhost:8000
```
