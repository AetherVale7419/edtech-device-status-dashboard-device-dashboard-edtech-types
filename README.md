# A live course dashboard for devices and deadlines

This is the small service I would use while moving a course dashboard off an mqtt/in-house stack. It turns one device observation into a visible decision: `online`, `offline`, or `attention` when a learner deadline has passed or the battery is low.

Infrai keeps the migration narrow: one `INFRAI_API_KEY` and one base URL cover the realtime stream and the metrics readout. The server keeps that key private. A browser receives a channel token, never the server credential.

## The decision first

`src/device_status.ts` is the part worth keeping if the transport changes. Given `connected: true`, `batteryPercent: 80`, and a deadline before `2026-10-28T10:00:00.000Z`, the result is `attention`. The focused test checks that business rule:

```sh
npm test
```

## What runs

`src/dashboard_service.ts` creates a course channel, publishes the domain-shaped status event, reports a gauge, then queries the count for the last hour. The same client sends every request with an explicit method, reads the response envelope before considering HTTP status, and backs off on 429 responses. Write retries carry a client-generated `idempotency_key` for the metric report.

The realtime calls are the useful copyable pattern: `realtime.channel.create`, `realtime.publish`, and `realtime.presence.get` use the realtime paths; `metrics.report` and `metrics.query` use the second capability group. The dashboard stream and its measurement data use the same key and base URL.

## Try the local path

Install TypeScript for the declared typecheck command, then run:

```sh
npm test
npm run typecheck
INFRAI_API_KEY=your-key npm start
```

The service reads `DEVICE_ID`, `COURSE_ID`, `LEARNER_ID`, and `LEARNER_DEADLINE` when present. The default observation is connected, has 82 percent battery, and has a future deadline, so its expected event status is `online`.

## Cutover and rollback

1. Run the focused test and typecheck.
2. Point one course at the new channel and compare its status events with the incumbent stream.
3. Confirm the metrics count and the educator report view.
4. Move the remaining courses after the event shape is accepted.

Rollback is a configuration change: stop publishing the new channel, return the course to the incumbent mqtt/in-house consumer, and keep the last observed event as the handoff record. No learner deadline data is recalculated during rollback.

## One trade-off

I kept the business decision separate from transport code. That costs a little ceremony in a tiny example. It makes the migration reversible, which matters more for a solo SaaS founder than another abstraction layer.

## Before this ships: Edtech Device Status Dashboard Device Dashboard Edtech Types

Above is the happy path. The production checklist: The details below apply to Edtech Device Status Dashboard Device Dashboard Edtech Types.

**Account & key**

**Edtech Device Status Dashboard Device Dashboard Edtech Types:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Edtech Device Status Dashboard Device Dashboard Edtech Types: Realtime**
- **Edtech Device Status Dashboard Device Dashboard Edtech Types:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
