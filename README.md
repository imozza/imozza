# bocahkuen

Security researcher working on bug bounty and open-source security, with a focus on auditing library code and reporting findings directly to vendors and maintainers.

**Focus:** PHP, C, and crypto libraries — input validation, memory safety, and denial-of-service issues in parsers and core libraries.

## Merged / landed upstream

- **libcap** — [PR #31](https://github.com/AndrewGMorgan/libcap_mirror/pull/31), hand-patched by the maintainer and landed upstream as commit [`404b2a5`](https://git.kernel.org/pub/scm/libs/libcap/libcap.git/commit/?id=404b2a539dcdeba07d9950cbd3332f033be6f533): `cap_set_file()`/`SetFile()` no longer blocks indefinitely opening a FIFO.
- **TagLib** — [PR #1530](https://github.com/taglib/taglib/pull/1530) (merged): apply `ByteVectorStream` bounds checks to `FileStream` and `DeferredWriteStream`, including 32-bit large-file handling.
- **php/php-src** — [PR #26462](https://github.com/php/php-src/pull/26462), landed by the maintainer as commit `3cd8faf`: always zeroize hash contexts on free in ext/hash.
- **libplist** — [PR #357](https://github.com/libimobiledevice/libplist/pull/357), landed by the maintainer with adjustments as commit [`2a01dfb`](https://github.com/libimobiledevice/libplist/commit/2a01dfbe9627a7e3263c1e4eb74b2c53db659ae8): fix hash-flooding quadratic behaviour in dictionary keys with keyed hashing and dynamic resizing.
- **libzip** — [PR #763](https://github.com/nih-at/libzip/pull/763), core `zipsh` fix taken upstream as commit [`cec7f0b`](https://github.com/nih-at/libzip/commit/cec7f0b1df8b73e609bff5992ad680e21a43fafa): do not reprocess separate option values as arguments.
- **libconfig** — [PR #347](https://github.com/hyperrealm/libconfig/pull/347) (merged): validate time-interval values in `config_setting_set_time_interval`, preventing uninitialized-buffer output and signed-overflow in normalization.

## Under review (not merged)

- [apache/wicket #2264](https://github.com/apache/wicket/pull/2264) — secure response-header defaults
- [php/php-src #26461](https://github.com/php/php-src/pull/26461) — make `HashContext` copy self-contained
- [google/flatbuffers #9640](https://github.com/google/flatbuffers/pull/9640) — signed vtable offset handling in table accessors
- [jquery/jquery #5961](https://github.com/jquery/jquery/pull/5961) — drop scripts inside template content in `parseHTML`
- [dovecot/core #364](https://github.com/dovecot/core/pull/364) — bound memory allocated while compiling a regex pattern
- [google/nsjail #503](https://github.com/google/nsjail/pull/503) — fail closed when legacy remount of a submount fails
- [vstakhov/libucl #455](https://github.com/vstakhov/libucl/pull/455) — strip `ZEROCOPY` for included files
- [akheron/jansson #797](https://github.com/akheron/jansson/pull/797) — limit recursion depth in `json_object_update_recursive`
- [yaml/libyaml #385](https://github.com/yaml/libyaml/pull/385) — index anchors in a hash table to avoid quadratic lookup

These are open pull requests awaiting maintainer review; they are not merged contributions.

## Projects

- [orbitguard-stellar](https://github.com/imozza/orbitguard-stellar) — spending guardrails and task escrow for AI agents on Stellar.
- [arisanshield](https://github.com/imozza/arisanshield) — community-savings escrow on Base with smart-contract dispute resolution.
- [hunt-sentinel](https://github.com/imozza/hunt-sentinel) — continuous security-audit agent for EVM smart contracts.
- [battle-training-bot-starter-kit](https://github.com/imozza/battle-training-bot-starter-kit) — Telegram battle-training game bot starter kit.

## Disclosure

My research is AI-assisted: I use AI tools to help explore code and draft patches, and I verify findings and fixes manually before submitting them. The status above distinguishes merged/landed work from pull requests still under review.

X: [@bocahkuen](https://twitter.com/bocahkuen)
