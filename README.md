<p align="center"><img src="icon-192.png" width="96" alt="MedTracker icon"></p>

<h1 align="center">MedTracker</h1>

<p align="center">A private, single-user health tracker backed by the owner's own Google Sheet.<br>
One HTML file, no framework, no build step, installable as a phone app.</p>

<p align="center"><a href="https://med.sheetpulse.org/">med.sheetpulse.org</a> · <a href="https://med.sheetpulse.org/privacy.html">Privacy policy</a></p>

---

> **Personal app, shared as reference code.** Sign-in is limited to the owner's account, so the live
> app won't open for anyone else. The repository holds code only: no health data, results or
> personal records are stored here.

## Features

- **Dashboard:** the latest readings against their target range, short- and long-term averages, and what is planned next.
- **Daily checklist:** one grid per month, with earlier months folded into a collapsible group per year.
- **Trend charts:** 1M / 3M / YTD / MAX ranges, the target band shaded, a tooltip on every point.
- **Lab results:** key markers as cards with their trend; double-click a test to see all its results on a graph. Every test has a plain-English explanation on its name.
- **Add entry:** a small form (dates in dd/mm/yyyy, with a calendar) that updates that day's row or adds one in the right place.
- **Reminders:** Web Push notifications at set times, skipped when the item is already done.
- **Two-way sync:** the Google Sheet is the only store; edits made in the sheet show up in the app on its next refresh.
- **Installable:** web app manifest and a small service worker; light and dark themes.

## How it works

- Plain HTML, CSS and JavaScript in a single `index.html`, with [D3.js](https://d3js.org/) for charts,
  [PapaParse](https://www.papaparse.com/) for CSV and [SheetJS](https://sheetjs.com/) for spreadsheets.
- **Sign in with Google**, optionally unlocked afterwards with Face ID / fingerprint (WebAuthn).
- Every request goes through a small private server owned by the user, which verifies the sign-in
  again on each call before it touches the Google Sheets API. The sheet itself is never published.
- Hosted on GitHub Pages.

## Privacy

- No analytics, trackers, ads or third-party cookies.
- Data moves only between the owner's browser, the owner's private server and the owner's Google account.
- The browser keeps a copy of the last loaded data so the app opens instantly; **Sign out** deletes it.

Details: [privacy policy](https://med.sheetpulse.org/privacy.html).
