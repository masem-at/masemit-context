# Pre-sale tests T1 / T2: going live

Spec: `_bmad-output/implementation-artifacts/spec-presale-tests-t1-t2.md`.
Brief: `_bmad-output/planning-artifacts/briefs/presale-tests-2026-12-11.md`.

| Test | Host | Path fallback | Offer |
|---|---|---|---|
| T1 | `salonprofil.masem.at` | `masem.at/test/salonprofil` | EUR 24/month subscription, trial until 2027-02-01 00:00 Vienna |
| T2 | `securityreview.masem.at` | `masem.at/test/securityreview` | EUR 149 one-off payment |

Prices, labels and the T1 start date live in `src/lib/presale/offers.ts`.
T1's checkout closes on its own (410) once the start date is less than 48 h
away, because Stripe refuses a closer `trial_end`.

## 1. Before going live (test mode)

- [ ] Migration `drizzle/0006_*` (`presale_orders`) applied to the database the
      deployment uses (`npm run db:migrate` with that `DATABASE_URL`).
- [ ] Local host routing: hosts entries `127.0.0.1 salonprofil.localhost` and
      `127.0.0.1 securityreview.localhost`, then
      `curl -sI -H "Host: salonprofil.localhost" localhost:3000/` answers 200
      and `curl -sI localhost:3000/` still answers 307 to `/en`.
- [ ] End-to-end in the **masemit-site** Stripe sandbox (never the Knobix one):
      `stripe login` into that sandbox, `stripe listen --forward-to
      localhost:3000/api/stripe/webhook`, put the printed `whsec_` into
      `.env.local` as `STRIPE_WEBHOOK_SECRET`, open
      `http://salonprofil.localhost:3000/?utm_source=meta&utm_campaign=test`,
      tick B2B, pay with `4242 4242 4242 4242`. Expect: the row in
      `presale_orders` is `paid`, one `[T1] … UTM meta / test` Slack message.
      Repeat for T2 (`securityreview.localhost`, `[T2]`, EUR 149,00).
- [ ] `stripe events resend <evt_id>` for one of them: no second Slack message.

## 2. Live switch (founder only — not done by code)

- [x] Stripe live account `acct_1Ulb4U1fcPKqW6ZF` (masemit-site) activated
      (KYC submitted 2026-12-12). The test key in `.env.local` belongs to a
      sandbox (`acct_1UlYO61mAe7a4TrL`).
- [x] Live mode: create the inclusive 20 % AT VAT tax rate; note its `txr_` id.
- [x] Live webhook destination, URL exactly
      `https://masem.at/api/stripe/webhook`: must be the apex (since
      2026-12-22 `www` 308-redirects to `masem.at`), no trailing slash (Next.js 308-redirects it), and Stripe
      does not follow redirects. Payload style **Snapshot**, not Thin (the
      handler expects the full Checkout Session). Subscribed to
      `checkout.session.completed` and
      `checkout.session.async_payment_succeeded`; note its `whsec_`.
- [x] Vercel production envs: `STRIPE_SECRET_KEY` (restricted `rk_live` key with
      Checkout Sessions: Write only, which is all the code calls),
      `STRIPE_TAX_RATE_ID` (live txr), `STRIPE_WEBHOOK_SECRET` (live whsec),
      `SLACK_ORDER_WEBHOOK_URL`. These are shared with the ad checkout:
      switching them switches both. Redeploy after changing them.
- [ ] Statement descriptor (Settings → Business → Public details) set to
      `MASEMIT`; it currently reads `MASEMAT`, which buyers will not recognise.
- [x] DNS: `salonprofil` and `securityreview` CNAME records on `masem.at` pointing
      at Vercel; both domains added to the masemit-site Vercel project.
- [ ] Smoke test on the live hosts: page renders without the site header, the
      footer reads "ein Angebot von masemIT e.U." and links to
      `https://masem.at/{de,en}/legal`.
- [x] One real live purchase per test (then refund / cancel in the dashboard)
      to see the `[T1]` / `[T2]` Slack message arrive. After the refund /
      cancel, delete those rows from `presale_orders` so they do not count as
      results. Done 2026-12-13: T1 paid and alerted; T2 was declined by the
      card issuer's fraud check (new merchant, night-time), accepted as passed.
      Rows deleted. Still open: cancel the T1 live subscription.
- [ ] Ads link to the subdomain root with `utm_source` / `utm_campaign` set
      (e.g. `?utm_source=meta&utm_campaign=salon-t1`, `?utm_source=reddit&…`).
- [ ] Pause the T1 ads by 2027-01-29: from then on the T1 checkout answers 410.

## 3. Running the tests

- Funnel: visits = page views by `utm_campaign` in the masemIT analytics
  (project `masem`); buy-button clicks = `presale_clicks` (`b2b_checked` false
  means the visitor was stopped by the B2B box); checkout started = rows in
  `presale_orders`; paid = `presale_orders` with status `paid` (set only by the
  webhook). The `presale_*` analytics events do not arrive: the tracker drops
  custom events without consent. Clicks are counted from 2026-12-14 on.
- T1 cancellation before the start: the buyer emails contact@masem.at; cancel
  the subscription in the Stripe dashboard (nothing has been charged).
- T2 delivery: the buyer emails the questionnaire and policies to
  contact@masem.at with the order id; the order id is the `presale_orders.id`
  and the session's `client_reference_id`.

## 4. After the tests

On a "go", re-point the subdomain at the new project; ads and links survive.
The existing T1 subscriptions and the webhook stay in this Stripe account
(masemit-site); the new project must take them over or they keep billing
through here.

On a "no", stop the money first: cancel every T1 subscription in the Stripe
dashboard before 2027-02-01, and refund every T2 order that will not be
delivered. Then remove the DNS records; the code can be deleted with
`src/app/test`, `src/components/presale`, `src/lib/presale` and
`src/app/api/presale` (the table can stay or be dropped).
