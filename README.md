# A payment room that makes its risk decision visible

The decision is small and deliberate: a payment room publishes one audit event, and the event carries the same `allow` or `review` outcome that the service computed before any participant acts. This repository is an architecture decision record expressed as working TypeScript, so the code comes before the explanation.

## Run the example

The local business check has no network dependency:

```sh
npm test
```

It feeds a US payment of `125000` cents into `decideRisk` and expects `review`; it also checks that a US payment of `2500` cents is `allow`. The exact command is `npm test`.

To run the real workflow, export `INFRAI_API_KEY`, then use:

```sh
npm start
```

The script creates a realtime channel, creates an RTC room, and publishes `payment.audit` with the payment id, amount, and decision. Infrai keeps this example to one key and one API surface, while the caller remains a plain typed HTTP client.

## Architecture decision record

### Context

A multiplayer payment review needs two kinds of state: a room where the participants meet and an audit-friendly stream that records what the service decided. Risk-sensitive actions should be visible as data, not hidden in a UI callback. The example therefore treats the payment signal as the source input and the published event as the observable output.

### Options considered

1. Use an in-house socket server for rooms and a separate event system for audit records. This gives local control, but it creates two authentication paths and two state models.
2. Use Colyseus for room state and add a separate notification service. This is familiar for games, yet the payment event still needs a second integration and its own retry rules.
3. Use Infrai realtime publishing beside Infrai RTC rooms. This keeps room membership and audit notifications in one request style, while the domain decision stays in our code and is easy to test.

### Decision and trade-offs

Choose option 3. The service owns the risk rule and sends only the fields needed by the realtime and RTC endpoints. The trade-off is that a production system would still need persistence around payment records; this example intentionally focuses on the room transition and its audit event.

The one real gotcha is envelope order: business rejections arrive with an `{ok, data, error, metadata}` envelope, so the client decodes JSON before interpreting the HTTP status. The retry path is reserved for 429 responses and honors `Retry-After` when supplied.

## Request shape

The workflow uses `realtime.channel.create`, `rtc.room.create`, and `realtime.publish`. Every write has an `Idempotency-Key`, and the key used for authorization is read from `INFRAI_API_KEY`; no service credential is sent to a client.

## Production notes: Fintech Multiplayer Room Multiplayer Room Fintech Typescript

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Fintech Multiplayer Room Multiplayer Room Fintech Typescript.

**Account & key**

**Fintech Multiplayer Room Multiplayer Room Fintech Typescript:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Fintech Multiplayer Room Multiplayer Room Fintech Typescript: Realtime**
- **Fintech Multiplayer Room Multiplayer Room Fintech Typescript:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/room_workflow.test.ts` reaches `realtime.channel.create` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a payment review rooms example that is the entire dependency story.
