# Paddle setup for the SignalRadar Pro button

The Buy button in `index.html` (`#pro-buy`) opens Paddle overlay checkout from the live client-side token and price ID already filled on that button. The `href` is still `PASTE_PADDLE_CHECKOUT_LINK_HERE` on purpose. Do not invent a checkout URL.

Paddle Billing is the merchant of record. Payouts can be sent by bank wire in CNY (see step 2). Polar is not used: Polar cannot pay a mainland China individual.

## Values on the Buy button

| Attribute | Current value |
|---|---|
| `data-paddle-client-token` | Filled with the live client-side token (`live_5b12e94dfba4a69d6c66fd02ad7`). This token is public. It is not an API key. |
| `data-paddle-price-id` | `pri_01m9tjm4enjy1318m6t366rv39` (the $10/month price). |
| `href` | `PASTE_PADDLE_CHECKOUT_LINK_HERE` (left in place). |

The button opens [Paddle Checkout](https://developer.paddle.com/build/checkout/build-overlay-checkout) on this page for every visitor, using that token and price ID. A `test_` token would be treated as sandbox (`Paddle.Environment.set("sandbox")`). The value on the button is a `live_` token.

Website approval for `seanxin126.github.io` is still **In review**. Live checkout on that domain may be refused until Paddle approves the host. Approval is separate from the price and the client-side token.

If `href` is a real `https://` URL and no longer contains `PASTE_PADDLE_CHECKOUT_LINK_HERE`, the button opens that URL and ignores the token and price ID.

Do **not** paste a one-customer payment link as the public Buy button. In the dashboard that link comes from Paddle → Invoices → New invoice → Generate payment link. It is a single transaction: your default payment link plus `?_ptxn=txn_...`. The first completed payment uses it up.

Publish the edited `index.html` to the `main` branch. GitHub Pages serves that branch, so the live site changes only after that deploy. This pull request does not do that deploy.

## What you set up in Paddle

Sandbox and live are different accounts. Products, prices, client-side tokens, and the default payment link in sandbox do not exist in live. Build and pay with test cards in sandbox, then recreate the same product and price in live and paste the live token and live price ID.

### 1. Seller account and verification

Create the Paddle account yourself. This repository does not create one.

Live charges and payouts require Paddle to verify you. Complete the individual seller verification the dashboard asks for. A sandbox account can test checkout without that verification.

### 2. Payout to a mainland China bank, in CNY

Paddle’s help center lists Chinese Yuan (CNY) as a payout currency and Bank/Wire Transfer as the method: [Can I be paid in my local currency?](https://www.paddle.com/help/manage/get-paid/can-i-be-paid-in-my-local-currency)

In Transfer Preferences:

1. Set the payment method to **Bank/Wire Transfer**.
2. Set the transfer currency to **CNY**.
3. Enter the bank details Paddle asks for.

Payout timing, from [When and how do I get paid?](https://www.paddle.com/help/manage/get-paid/when-and-how-do-i-get-paid):

- Payouts run once a month. They are not an on-demand withdrawal.
- On the 1st, a balance over the threshold you set becomes a payout. The minimum threshold is $100 (or £100 / €100 when the balance currency is GBP or EUR).
- Paddle sends the payout by the 15th. After it is marked sent, the bank can take up to 3 working days.
- If the transfer currency differs from the balance currency, Paddle may apply a conversion margin of up to 1.5%. The bank may charge its own fee. Paddle also says a $15 SWIFT fee may apply for certain countries.

Set the balance currency under Paddle → My account → Settings → Currencies. Paddle holds earnings in that currency before the CNY wire. The customer-facing price stays USD 10 per month; you do not have to price the product in CNY.

### 3. Product and the $10/month price

Dashboard: Paddle → Catalog → Products → New product.

- Name: SignalRadar Pro.
- Description: higher caps on competitor-pain-mcp and saas-pricing-changelog-mcp. The seller emails the Pro key after payment.
- Tax category: `saas` or `standard` (both exist on every Paddle account).

Then add one price on that product:

- Amount: USD 10.00 (Paddle’s API stores this as `"1000"` in the lowest denomination).
- Billing cycle: monthly (`interval` month, `frequency` 1).
- Quantity minimum 1 and maximum 1. Paddle’s default quantity range is 1–100; a public button should not sell 100 seats.

The live price ID on the button is `pri_01m9tjm4enjy1318m6t366rv39`.

Docs: [Create products and prices](https://developer.paddle.com/build/products/create-products-prices/).

### 4. Client-side token

Dashboard: Paddle → My account → Settings → Authentication → create a client-side token.

The live client-side token is already filled in `data-paddle-client-token` on `#pro-buy`. Client-side tokens are meant to be published on a webpage. Do not put a Paddle API key, or the license private key, in `index.html`.

### 5. Approve the GitHub Pages host (live)

Dashboard: Paddle → My account → Settings → Website approval.

Submit the host `seanxin126.github.io`. As of this note, that approval is **In review**. Live checkout on `seanxin126.github.io` may be refused until Paddle approves it, even though the client-side token and price ID are already on the button. The host must match an approved domain exactly (or its `www.` form). Approving `github.io` or another subdomain does not approve this host.

Sandbox does not require domain approval, including on localhost. The live site is not localhost.

### 6. Default payment link

Dashboard: Paddle → Checkout → Checkout configuration → Default payment link.

Set:

```text
https://seanxin126.github.io/signalradar/
```

Paddle refuses to create transactions until this is set. Checkout payment links and the “update payment method” links in Paddle’s subscription emails use this URL plus `?_ptxn=` and a transaction ID.

This page loads Paddle.js only after a real client-side token and `pri_` price ID are in the button. Those `?_ptxn=` links open checkout only when Paddle.js has initialized. Set the default payment link in both sandbox and live. On live, the domain must already be approved.

Docs: [Set your default payment link](https://developer.paddle.com/build/transactions/default-payment-link/).

### 7. Payment methods

Dashboard: Paddle → Checkout → Checkout configuration → Payment methods.

Card is always available for checkout. Turn on any other methods you want. You do not open a separate card-merchant account; Paddle is the merchant of record.

## After someone pays: email a signed SRPRO1 key

Both MCP servers unlock Pro only for a signed `SRPRO1` license in `SIGNALRADAR_PRO_KEY`. A non-empty random string does not unlock Pro. The token form is `SRPRO1.<payload>.<signature>`, an Ed25519 signature over a payload whose product id is `signalradar-pro`. The servers do not call Paddle to check the key.

The landing page says one key works in both servers. That is the intended product: the two license formats are being aligned so one issued key verifies on both.

Those formats are not the same bytes yet:

- `competitor-pain-mcp` on `cursor/paddle-signed-pro-license-c901` signs the base64url text of JSON fields `v`, `product`, `plan`, `email`, `iat`, `exp`, and checks a JWK public key (`billing.config.js`, still `REPLACE_WITH_ED25519_PUBLIC_KEY`). Pro raises the scan cap from 5 to 500.
- `saas-pricing-changelog-mcp` on `cursor/paddle-signed-licenses-e5f8` signs the raw JSON `{exp, product, sub, v}` and checks a PEM public key (`seller.config.js`, still `REPLACE_WITH_ED25519_PUBLIC_KEY_PEM`). Pro raises the per-call target cap from 3 to 50.

Until that alignment is what buyers run, and the same public key is configured in both servers, a key from one repo’s issuer can fail on the other. The public key placeholders above mean Pro stays off until you paste the public key only. Never commit the private key.

There is no webhook receiver on this GitHub Pages site. Canceling in Paddle does not delete a key from someone’s MCP config. The signature carries an expiry; after `exp`, verification fails and the server stays on the free cap.

When a transaction completes:

1. Open Paddle → Transactions and copy the customer email.
2. Sign an `SRPRO1` license for that buyer and email the key. Issuing is manual.
3. They paste that same key into `SIGNALRADAR_PRO_KEY` on each MCP server and restart the client. The landing page already says to expect that email and shows the config.

The landing page states this manual email on purpose. It does not say Paddle, or this site, will generate or install a key.

## Sandbox test

The button already has the live client-side token and price ID `pri_01m9tjm4enjy1318m6t366rv39`. A sandbox test means temporarily swapping both values for the sandbox `test_` token and sandbox `pri_` price, then putting these live values back. A sandbox price ID will not charge against the live token.

Paddle’s overlay test card is `4242 4242 4242 4242`, any name, any future expiry, CVV `100`: [Build an overlay checkout](https://developer.paddle.com/build/checkout/build-overlay-checkout). Live overlay on `seanxin126.github.io` can still fail while website approval is In review.
