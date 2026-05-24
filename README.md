# NMI Sandbox Tokenize

A single-page tool for generating NMI payment tokens against the **NMI sandbox** via [Collect.js](https://secure.nmi.com/token/Collect.js).

**Live page:** https://tadejpolajnar.github.io/nmi-sandbox-tokenize/nmi-tokenize.html

## Why this exists

When developing or debugging payment flows against the NMI sandbox, we frequently need a fresh, valid payment token (`payment_token`) — for example to:

- Manually test a backend endpoint that expects a tokenized card (so we never touch raw PAN/CVV).
- Reproduce a bug end-to-end against staging without spinning up the full frontend checkout.
- Verify a new sandbox account or Tokenization Key is wired up correctly before integrating it.
- Hand a known-good token to a teammate / Postman collection / curl reproduction.

Spinning up the full app every time just to grab a token is overkill, so this static page does the bare minimum: load Collect.js with a public Tokenization Key, render the hosted card fields, and print the returned token.

## Usage

1. Open the live page (link above).
2. Paste your **Public Tokenization Key** from NMI's *Public Security Keys* page (Source = "Tokenization") and click **Load Collect.js**.
3. Fill the sandbox card form (e.g. `4111 1111 1111 1111`, any future expiry, any 3-digit CVV).
4. Click **Tokenize** — the resulting payment token appears in the *Result* box and is also logged to the browser console as `PAYMENT_TOKEN:`.

## Security notes

- This page is **sandbox-only**. Do not use it with production NMI keys.
- No secrets are baked into the page — the public Tokenization Key is entered at runtime by the user.
- Card data never touches this page directly; Collect.js renders hosted iframes for the PAN/expiry/CVV fields.
