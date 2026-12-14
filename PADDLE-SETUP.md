# Paddle setup for the SignalRadar Pro button

The Buy button in `index.html` (`#pro-buy`) does not take payment while its placeholders are unchanged. Paste the values from your own Paddle account. Do not invent a checkout URL.

Paddle Billing is the merchant of record. Payouts can be sent by bank wire in CNY (see step 2). Polar is not used: Polar cannot pay a mainland China individual.

## What to paste into `index.html`

The button has three placeholders:

| Attribute | Placeholder | Replace with |
|---|---|---|
| `data-paddle-client-token` | `PASTE_PADDLE_CLIENT_TOKEN_HERE` | Client-side token from Paddle → My account → Settings → Authentication. Sandbox tokens start with `test_`. Live tokens start with `live_`. |
| `data-paddle-price-id` | `PASTE_PADDLE_PRICE_ID_HERE` | Price ID of the $10/month price. It starts with `pri_`. Copy the price ID, not the product ID (`pro_`). |
| `href` | `PASTE_PADDLE_CHECKOUT_LINK_HERE` | Leave this in place if you paste the token and price ID. Replace it only when you have a reusable `https://` checkout URL. |

Preferred path for this static site: paste the **client-side token** and the **`pri_` price ID**, and leave the `href` placeholder as it is. The button then opens [Paddle Checkout](https://developer.paddle.com/build/checkout/build-overlay-checkout) on this page for every visitor. A `test_` token is treated as sandbox (`Paddle.Environment.set("sandbox")`) and the page says so.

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

Copy the price ID (`pri_...`) from the price row menu → Copy price ID.

Docs: [Create products and prices](https://developer.paddle.com/build/products/create-products-prices/).

### 4. Client-side token

Dashboard: Paddle → My account → Settings → Authentication → create a client-side token.

Paste that token into `data-paddle-client-token`. Client-side tokens are meant to be published on a webpage. Do not put a Paddle API key in `index.html`.

### 5. Approve the GitHub Pages host (live)

Dashboard: Paddle → My account → Settings → Website approval.

Submit the host `seanxin126.github.io`. Live checkout fails until Paddle approves it. The host must match an approved domain exactly (or its `www.` form). Approving `github.io` or another subdomain does not approve this host.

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

## After someone pays: email the key yourself

Both MCP servers unlock Pro when `SIGNALRADAR_PRO_KEY` is any non-empty string. Confirmed in their `index.js` files:

- `competitor-pain-mcp` — `isPro()` is true when the trimmed env var has length greater than 0. Pro raises the scan cap from 5 to 500. The server does not call Paddle.
- `saas-pricing-changelog-mcp` — `isPro()` is the same check. Pro raises the per-call target cap from 3 to 50 for `check_competitor_releases` and `scan_pricing_changes`. The server does not call Paddle.

There is no webhook receiver on this GitHub Pages site, and the servers do not ask Paddle whether a subscription is still active. Canceling in Paddle does not remove a key from someone’s MCP config.

When a transaction completes:

1. Open Paddle → Transactions and copy the customer email.
2. Email that person a Pro key you choose.
3. They paste it into `SIGNALRADAR_PRO_KEY` and restart the MCP client. The landing page already tells them to expect that email and shows the config.

The landing page states this manual email on purpose. It does not say Paddle, or this site, will generate or install a key.

`competitor-pain-mcp`’s README and in-server upgrade notice still say Pro is $0/mo and mention “full history & custom radars”. The server code only changes the result cap. This page advertises the cap the code enforces, at $10/mo. Updating that other repository is separate from this site.

## Sandbox test, then live

1. Paste the sandbox `test_` token and the sandbox `pri_` price into `index.html`.
2. Open the page, click Buy Pro, and pay with card `4242 4242 4242 4242`, any name, any future expiry, CVV `100`.
3. Confirm the overlay shows a $10/month subscription.
4. Replace both values with the **live** token and **live** price ID before you send anyone to the public site. A sandbox price ID will not charge in a live account, and the reverse is also true.

Docs for the test card: [Build an overlay checkout](https://developer.paddle.com/build/checkout/build-overlay-checkout).
