# Infosys · Plate and glass washing, Gurgaon

Static client dashboard by InfinityBox (no build step), same build as bt-gurgaon. Private: client data. Approved by ops (Harsh, 15 Dec 2026) for hosting on InfinityBoxTech behind the client login; no link goes to Infosys until the login works.

- `index.html` the page: Service record and Escalations tabs, Nov/Dec month toggle. Loads `portal-login.js` with `data-site="infosys-ggn"` (the site needs to be added to the portal auth before the login works).
- `data/daily.json` one row per day: delivered, collected and end-of-day stock per SKU (5CP/3CP plates, water and tea glasses, spoons, forks, crates), challan counts, notes. `provisional: true` = taken from the delivery/return challans until the stock report is posted.
- `data/photos.json` daily stock reports (kind `stock`, shown full width) and delivery/return challans (`dc`, `rc`)
- `data/escalations.json` issues raised by the Infosys site team, with response and status
- `data/meta.json` last updated time and item labels

Sources: Satish Chauhan's nightly "Closing stock at Infosys" report and the "Infosys <> Infinitybox GGN" WhatsApp group (dispatch and return challans). Data: 2 Nov – 16 Dec 2026. Days without a stock report (7–11 and 14–15 Dec) are filled in from the challans.
