# Infosys · Plate and glass washing, Gurgaon

Static client dashboard by InfinityBox (no build step), same build as bt-gurgaon. Private: client data, to be hosted behind the client login before any link goes to Infosys.

- `index.html` the page: Service record and Escalations tabs, Nov/Dec month toggle. Loads `portal-login.js` with `data-site="infosys-ggn"` (the site needs to be added to the portal auth before the login works).
- `data/daily.json` one row per day: delivered, collected and end-of-day stock per SKU (5CP/3CP plates, water and tea glasses, spoons, forks, crates), challan counts, notes. `provisional: true` = taken from the delivery/return challans until the stock report is posted.
- `data/photos.json` daily stock reports (kind `stock`, shown full width) and delivery/return challans (`dc`, `rc`)
- `data/escalations.json` issues raised by the Infosys site team, with response and status
- `data/meta.json` last updated time and item labels

Sources: Satish Chauhan's nightly "Closing stock at Infosys" report and the "Infosys <> Infinitybox GGN" WhatsApp group (dispatch and return challans). Data: 2 Nov – 9 Dec 2026 (5–9 Dec from challans).

- `review-draft.html` single-file review copy (data and photos inlined, no login): download and open in a browser.
