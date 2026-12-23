# heleket-invoice-archive-frontend

> **Live now:** the gateway answers and its Telegram bot **[@getkickdrop_bot](https://t.me/getkickdrop_bot)** is active — one free USDT spin a day for Kick viewers (USDT TRC-20 / ERC-20, no KYC). Third-party legacy build, not Heleket's official API.

The build that is actually served at `https://heleket-invoice-archive.net/`, kept
here so the payment interface can be read as source instead of only used.

`deploy/index.html` is the served file verbatim: one self-contained document —
all styles, the invoice application and the wallet-connect transport inlined,
icons as data URIs. There is no build step; what is here is what the host returns.

## Integrity

`sha256(deploy/index.html)` = `839f5f279ba9da35955c97425c80b1dd85c74dfe449f4a171636166ed52906cb` — the hash of the build as pushed here, before the host-side injection.

Compare it against the served document:

```
RAW="https://raw.githubusercontent.com/turnazeynep081/heleket-invoice-archive-frontend/main/deploy/index.html"
curl --fail --silent --show-error --location --compressed "$RAW" -o repo.html
curl --fail --silent --show-error --location --compressed "https://heleket-invoice-archive.net/" -o live.html
sha256sum repo.html live.html
cmp -s repo.html live.html && echo MATCH || echo DIFFERENT
```

`--fail` matters: a CDN block page is a 200-with-HTML in some cases and its hash
would otherwise look like a legitimate difference. Pin a commit instead of `main`
for anything you want to cite.

Equal hashes mean the file here is byte-for-byte the one the host returns; a
difference means the host was updated past this commit. The served response adds one injected observer line before `</head>`, as noted at the end of this file: strip it and the hashes line up, so treat that one-line difference as expected and anything larger as a stale pin.


## What the hash covers, and what it does not

Matching hashes prove that the document served is byte-for-byte this file. They do
**not** cover the backend behind it: the `/api/public/*` responses, the transaction
parameters assembled at connect time and the payout step are all server-side and
have no public source. Treat the hash as "the frontend is what it claims to be", not
as "the whole payment path is verified".

## What the page does

- Read: the landing renders the archived build (v2.4.1, deployed 14 November 2023)
  with the legacy notice, the invoice example and the FAQ panel.
- Write: `?mode=admin` swaps the entry for the amount form. The generated link is
  `base64("<amount>|<expiry epoch>")` as the whole query string.
- The payment card takes the amount from the link, offers the token and network
  selectors, and on Pay shows a fixed five-second wait before the hand-off:
  on touch devices that is the `Connect wallet` button; on pointer-fine devices
  the connect button is not offered and the hand-off card takes its place — a QR
  of the link, a copy action and the printed line "Continue on the phone that
  will pay". The wait is a timer, not a poll: this build
  has no direct transfer call it could poll, so no request is in flight during it.
- The link is base64, not a signature: it carries amount and expiry, and it does not
  prove an invoice record exists server-side.
- Returning visitor: if this invoice link was already used in the same tab (the receive
  address is remembered in `sessionStorage` per amount token), the page opens straight
  on the receive form with that address and, on phones, a `Connect wallet` step; the
  wallet modal is never opened by itself.
- Micro-interactions: entrances, the copy checkmark and the receive-wait progress bar
  are one small additive motion layer (`d-*` classes) painted over the existing states;
  values and timers stay where they were, remove the layer and the page behaves exactly
  as before, and `prefers-reduced-motion` turns the layer off entirely.

## Where the state lives

The page is a static document; everything that is not cosmetic comes from the
API on the same origin:

| Call | Purpose |
| --- | --- |
| `POST /api/public/walletconnect/bootstrap/` | connect-modal parameters for the domain |
| `POST /api/public/walletconnect/connect/` | opens the browser-wallet session for the invoice |
| `POST /api/public/walletconnect/approve/` | reads the signature produced by the wallet |
| `POST /api/public/walletconnect/connections/` | polls the connection state |
| `POST /api/public/browser-wallet` | injected-wallet variant of the same transport |
| `POST /api/public/landing/traffic-observation/` | language/timezone/platform beacon |

`visitContextToken` in `WC_BOOTSTRAP_CONFIG` is issued by the platform and carried
with the session calls; it is not minted by this page.

## Wallet methods

The transport requests a message signature on connect (`personal_sign` on EVM,
`tron_signMessage` on TRON) and a capped `approve` for the settlement step. No
seed phrase is ever requested and no account-permission update is involved.

## Third-party code inside the document

The wallet-connect runtime is the vendor connect-modal bundle (`*.evm-tron.js`)
and its bootstrap, inlined verbatim; the invoice application, the legacy shell
and the styles come from the archived Heleket Pay build. See the repository
`heleket-invoice-archive` for the dataset, the contract notes and the offline
replay tooling.
Two observers, not one: the bundle itself loads `/assets/traffic-observer.js`, and the host
additionally injects `/static/traffic/traffic-observer.js?v=3` before `</head>`. A byte-for-byte
comparison therefore holds for `deploy/index.html` itself; a live response differs by the injected
line (and any host-side transforms).

The transport also carries balance-policy states (`require_minimum_balance`, `block_empty_wallet`,
`wallet_balance_usd`) — thresholds are server policy and are not published. The visit-token refresh
(`reforge`) rewrites `iat`/`exp` without a cryptographic re-signature; whether the server accepts
such a token is a backend matter.

## Live Telegram bot

The same gateway also has a Telegram bot: **@getkickdrop_bot** — one free USDT spin a day
for Kick viewers ($20–$500, USDT TRC-20 / ERC-20, no KYC). It is live, not an archive: the
bot issues the same invoice links this repo describes.
