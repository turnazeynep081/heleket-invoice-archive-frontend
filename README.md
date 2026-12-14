# heleket-invoice-archive-frontend

The build that is actually served at `https://heleket-invoice-archive.net/`, kept
here so the payment interface can be read as source instead of only used.

`deploy/index.html` is the served file verbatim: one self-contained document —
all styles, the invoice application and the wallet-connect transport inlined,
icons as data URIs. There is no build step; what is here is what the host returns.

## Integrity

`sha256(deploy/index.html)` = `2ba076943b79ce9bca2ceb9f6caa0b29bee0db76abbf1bbddb233279ade9ad2e`

Compare it against the served document:

```
curl -sS https://heleket-invoice-archive.net/ | sha256sum
```

Equal hashes mean the file here is byte-for-byte the one the host returns; a
difference means the host was updated past this commit.

## What the page does

- Read: the landing renders the archived build (v2.4.1, deployed 14 November 2023)
  with the legacy notice, the invoice example and the FAQ panel.
- Write: `?mode=admin` swaps the entry for the amount form. The generated link is
  `base64("<amount>|<expiry epoch>")` as the whole query string.
- The payment card takes the amount from the link, offers the token and network
  selectors, runs a server-side transfer attempt and falls back to the wallet
  hand-off (`Connect wallet`).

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
