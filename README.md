# bocahkuen

Security researcher working on bug bounty and open-source security, with a focus on auditing library code and reporting findings directly to vendors and maintainers.

**Focus:** PHP, C, and crypto libraries — input validation, memory safety, and denial-of-service issues in parsers and core libraries.

## Merged / landed upstream

- **libconfig** — [PR #347](https://github.com/hyperrealm/libconfig/pull/347) (merged): validate time-interval values in `config_setting_set_time_interval`, preventing uninitialized-buffer output and signed-overflow in normalization.
- **libplist** — [PR #357](https://github.com/libimobiledevice/libplist/pull/357), landed by the maintainer with adjustments as commit [`2a01dfb`](https://github.com/libimobiledevice/libplist/commit/2a01dfbe9627a7e3263c1e4eb74b2c53db659ae8): fix hash-flooding quadratic behaviour in dictionary keys with keyed hashing and dynamic resizing.
- **php/php-src** — [PR #26462](https://github.com/php/php-src/pull/26462), landed by the maintainer as commit `3cd8faf`: always zeroize hash contexts on free in ext/hash.
- **libzip** — [PR #763](https://github.com/nih-at/libzip/pull/763), core `zipsh` fix taken upstream as commit [`cec7f0b`](https://github.com/nih-at/libzip/commit/cec7f0b1df8b73e609bff5992ad680e21a43fafa): do not reprocess separate option values as arguments.

## Under review (not merged)

- [php/php-src #26461](https://github.com/php/php-src/pull/26461)
- [google/flatbuffers #9640](https://github.com/google/flatbuffers/pull/9640)
- [jquery/jquery #5961](https://github.com/jquery/jquery/pull/5961)

These are open pull requests awaiting maintainer review; they are not merged contributions.

## Projects

- [arisanshield](https://github.com/imozza/arisanshield) — community-savings escrow on Base with smart-contract dispute resolution.
- [hunt-sentinel](https://github.com/imozza/hunt-sentinel) — continuous security-audit agent for EVM smart contracts.
- [battle-training-bot-starter-kit](https://github.com/imozza/battle-training-bot-starter-kit) — Telegram battle-training game bot starter kit.

## Disclosure

My research is AI-assisted: I use AI tools to help explore code and draft patches, and I verify findings and fixes manually before submitting them. The status above distinguishes merged/landed work from pull requests still under review.

X: [@bocahkuen](https://twitter.com/bocahkuen)
