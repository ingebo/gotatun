# wg-multipath fork

This branch merges upstream GotaTun releases and retains a larger WireGuard
replay window for fiber/mobile aggregation. Current upstream baseline: **v0.10.3**
(`c541472b40ec489ba7bdfd048512e89e556c7a3c`).

The changes in `gotatun/src/noise/session.rs` are intentionally small:

- Retain 65,536 counters instead of upstream's 8,192 so mobile packets can arrive
  behind a large burst on the fiber path. This costs 8 KiB per session instead
  of 1 KiB and continues to reject duplicate counters.
- Compare counter distances using saturating subtraction. Adding the larger
  window to a counter can overflow near the transport message limit.
- Test delayed packets, duplicates, expired history, and near-limit counters.

The workspace also requires patched `rand` 0.9.5, and its lockfile updates
`event-listener`, `crossbeam-epoch`, and `time` to address RustSec advisories.

Keep upstream's `REJECT_AFTER_MESSAGES` enforcement when merging updates. The
larger receive history does not authorize extending a session's nonce lifetime.
The upstream audit does not cover the fork's modifications or wg-multipath.

Before publishing an update, review the diff against the upstream release and
run the library tests (including `mock_instant` timer tests) and Clippy. On macOS,
the repository's Cargo runner uses sudo; the library-only checks can use an
`env` runner without creating a TUN device:

```sh
cargo test --locked -p gotatun --lib --features mock_instant \
  --config 'target.aarch64-apple-darwin.runner="env"'
cargo clippy --locked -p gotatun --lib -- -D warnings
```

Publish the fork commit before changing wg-multipath's pinned Git revision, then
run wg-multipath's tests against that exact revision in both tunnel modes.

The full upstream workspace still contains legacy CLI/benchmark dependencies
with maintenance warnings (`atty`, `daemonize`, `proc-macro-error`, `bincode`),
including `atty`'s unsoundness advisory. These are not in wg-multipath's dependency
graph. They need a separate CLI/benchmark dependency migration before claiming a
warning-free audit of the entire GotaTun workspace.
