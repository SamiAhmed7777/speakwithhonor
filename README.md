# SpeakWithHonor

Message conversation and membership model in native Blood.

## Implemented

Ordered messages, membership checks, cursor paging, idempotent submissions and rejection of conflicting replays.

## Verify

Blood 0.0.27 (b574eb11):

```sh
blood check
blood lint
blood test --engine vm
```

Three executable VM tests exercise the application-specific API.

## Limits

This is an in-memory model; actor authentication must be supplied by a trusted host. No network or end-to-end encryption, real accounts, delivery or storage. Do not use for private conversations yet. Reuse upstream HTTP/WebSocket and reviewed authenticated encryption rather than implementing transports yourself.

Pre-alpha development library. [Ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md). MIT software license.
