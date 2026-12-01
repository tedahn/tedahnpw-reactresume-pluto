# Visit Log Fixes — 2026-12-01

## Why

Ted's own phone stopped showing up in the Visits tab, even after `?notrack=0`, while his résumé request from the same browser arrived. A direct test post to the Apps Script logged fine, so the loss was in the browser.

## Changes

- **Do Not Track is no longer honoured** (Ted's choice). Global Privacy Control and the `?notrack=1` owner opt-out still are.
- **Page views are sent with `fetch` (keepalive, no-cors)**, the same way the request form posts. A `sendBeacon` call can report success and never arrive, which leaves no trace. The `leave` event still tries a beacon first because it fires while the page is hidden or closing. `send()` is now exported and covered by a unit test.
- **`npm test` fixed**: `node --test src/lib/` treats the folder as a file and fails on Node 20/22; the script now runs `src/lib/*.test.mjs` (27 tests pass).
- **Apps Script (private, not in this repo)**: a résumé request now also writes the email into "Known as" for that browser's earlier rows in the Visits tab. Before, only rows logged after the request were labelled. The updated source is in Ted's Drive ("Resume emailed — Code.gs (2026-12-01 …)") and must be pasted into the Apps Script project and deployed as a new version of the existing deployment so the `/exec` URL stays the same. Existing rows were labelled by hand the same day.
