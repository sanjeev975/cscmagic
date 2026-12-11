# Free trial + subscription: setup

The feature is **OFF by default**. Until you set the variables below, the app works exactly as before.

## Turn on the free trial (3 free exports)
1. Vercel → your project → **Storage** → create/connect **Upstash Redis** (free tier is enough). This adds `KV_REST_API_URL` and `KV_REST_API_TOKEN` (or `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN`).
2. Vercel → Settings → Environment Variables, add:
   - `TRIAL_ENABLED` = `1`
   - `TRIAL_SECRET` = a random string of 32+ characters (keep it secret; never commit it)
3. Redeploy.

Optional: `TRIAL_LIMIT` (default 3), `TRIAL_IP_LIMIT` (default 12 new trials per network per 30 days).

How it counts: each browser gets a signed cookie. One "use" = exporting a sheet for a new photo set. Re-exporting the same photos (any format, any crop/layout) is free. A new photo costs one trial.
If the server is unreachable, the app lets the user continue (at most 2 unchecked exports in a row), so a hiccup never breaks the app.

## Payments (hidden until you enable)
Add these variables, then redeploy:
- `PAYMENTS_ENABLED` = `1`
- `UPI_QR_PATH` = e.g. `/upi-qr.png` (commit your QR image in the repo root). That alone is enough; `UPI_ID`/`UPI_NAME` are now optional extras
- `ADMIN_TOKEN` = random string of 24+ characters

Flow: user pays by UPI and enters the UTR + mobile/email → request appears as "pending" (no access yet) → **you** open `https://your-site/admin`, enter the token, check the money arrived in your bank, and press **Approve**. Plans: 1 month ₹99, 3 months ₹259, 6 months ₹499, 1 year ₹699 (change in `lib/config.js`). Renewals add time on top. Users can restore a plan on up to 3 browsers with UTR + contact.

## Honest limits
Exports happen in the browser, so a determined developer could bypass the check. This "normal" level stops ordinary users (cookie clearing from the same network is capped). Trials are consumed when the export is permitted.
