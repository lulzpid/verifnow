# verifnow

Typed Node.js client for the [VerifNow](https://verifnow.com) SMS-activation API.

VerifNow rents US phone numbers and relays the SMS they receive. You ask for a line covering the
services you care about (Gmail, Uber, Twitter, ...), trigger the verification somewhere else, and
read the code off an event instead of polling. The client speaks the vendor's bidirectional
JSON-RPC 2.0 WebSocket API, so codes arrive in well under a second.

## Status

Archived snapshot of the 2023 release (`verifnow@1.0.2` is still on npm).

The `sms.verifnow.com` host this client targets no longer resolves (checked 2026-11-21).
`verifnow.com` itself is up and still sells numbers, now paid in crypto, but the current app is a
rewrite and exposes a different API surface. Treat this as a readable reference for the old
contract, not a working client.

## How it works

Two steps, unlike the HTTP-polling clients it replaced:

1. **HTTP** — `getLine(['GMAIL', 'TWITTER'], 93446)` requests a number for those services, in an
   optional US ZIP code.
2. **WebSocket** — a `Connection` subscribes with your API key and emits `smsNotification` for
   every message arriving on a subscribed line. Multiple subscriptions can be live at once, so
   filter on `phoneNumber`.

The transport is `wss://sms.verifnow.com/api/ws`. VerifNow runs
[JSON-RPC 2.0](https://www.jsonrpc.org/specification) in both directions — the server pushes
notification messages the way a client normally would — which is why the client wraps a
`JSONRPCServerAndClient` rather than a plain socket. Keepalive pings run every 30s; the socket
reconnects on close.

## Install

```sh
npm i -g verifnow
export VERIFNOW_KEY='YOUR_KEY'
```

Node 16+.

## Usage

```js
import { getLine, Connection } from 'verifnow'
import parse from 'parse-otp-message' // optional, extracts the numeric OTP

const conn = new Connection()
await conn.subscribe()

// A number that can receive Gmail and Twitter codes, in the 93446 area
const { phoneNumber } = await getLine(['GMAIL', 'TWITTER'], '93446')

// ...do the work that triggers the SMS...

const notif = await new Promise((resolve) =>
  conn.on('smsNotification', (data) => data.phoneNumber === phoneNumber && resolve(data))
)
const { code } = parse(notif.text)
```

`getAccountInfo`, `getCurrentLine`, `checkService`, `getLine` cover the HTTP side; `Connection`
exposes `subscribe`, `unsubscribe`, `getSubscribedUserIds` and `queryRecentSms` (a five-minute
catch-up after a disconnect, not a polling loop). Full signatures live in
[`docs/README.md`](docs/README.md).

## Provenance

Written in early 2023 to sit in an anti-detection toolchain: stealth browser automation that needed
to clear SMS verification on services that gate signup. The pieces of that toolchain are the
sibling repos — `5socks` for proxy hygiene, `smspva-client` for the older HTTP-polling competitor.
VerifNow was the interesting one because the WebSocket API turned the awkward part, waiting for a
code, into an event instead of a timer.

## Credits

Heavily inspired by [sms-number-verifier](https://github.com/transitive-bullshit/sms-number-verifier).

## License

[MIT](LICENSE)
