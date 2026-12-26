# IL inbound SLA dashboard (static mirror)

Single self-contained `index.html`. It reads live data straight from Firestore
(project `il-hourly-sla`, collections `days/{date}` and `ils/{date}`) using the
same public web API key the Firebase-hosted copy uses.

No call data is stored in this repository. The original lives at
https://il-hourly-sla.web.app/ - this mirror exists because some office networks
block the `*.web.app` / `*.firebaseapp.com` domains while allowing
`firestore.googleapis.com`.
