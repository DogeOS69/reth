# Upstream Patch Queue

## Baseline and scope

PR #25 merged at `a4fa1c2dc4a97264af1078b6f412f27db07cb53c`. The former
`reth-v2.8.1-base` branch was renamed to `reth-v2.8.1` after the merge. The
canonical branch carries the patch queue based on pristine upstream Reth
**v2.8.1** commit `d763342fa185e4e90ee79dc65f6a5706168b0bcb` (annotated tag
object `4cc0d7fd383157e1b681f91f3cf81c97976fe648`). The audited DogeOS source is
`005acc083ccad7c6d76b28e2da8cbe7593cc3a14` on `dogeos-reth/dogeos`, including its
`UPSTREAM_PATCHES.md`. The previous fork was based on v2.0.0
`eb4c15e5e36d8776d46629beae4c0a69af7ab04f`; that branch was not upgraded or merged.

The v2.8.1 dependency family stays at **revm 43.0.3 / alloy-evm 0.39.0**.
No EVM2 or DogeOS/Scroll protocol rules are added. Dependency differences include
the existing workspace `async-trait` dependency needed by `HeaderTransform`, the
five retained certificate trust package updates, and the compatible dependency
updates in the CI follow-up below. That follow-up also includes behavior-preserving
source lint fixes and Cyclops workflow gating; it adds no core or protocol changes.

## Retained: downloaded header transformation

- Source: `f851224ee9aaf21c76a14e844cbd12d9756f5f3b`.
- v2.8.1 has no `HeaderTransform` or equivalent configurable asynchronous hook in
  `StateFetcher::on_block_headers_response`. Its existing peer-response heuristics
  and follow-up scheduling operate on the raw response.
- Retain `NetworkConfig::header_transform` and `transform::header::HeaderTransform`.
  Apply the hook only to successful downloaded-header responses, after raw-response
  heuristics and before downloader validation/persistence. The default remains
  synchronous; error responses bypass the transform. Header count and ordering
  remain the adapter's contract; serving responses are unchanged.
- Adapt construction sites to v2.8.1's additional fetch request types. Spawn the
  transform in the caller's tracing span. No chain-specific transformation is
  implemented in Reth. `StateFetcher` owns the transform tasks, skips closed
  downloader responses and cancels pending `map` futures when the downloader
  cancels or the fetcher shuts down. Rollup's `spawn_blocking` Rayon work can
  keep running after `map` is dropped. Stopping work that has already started
  requires cooperation from the adapter.
- Regression tests cover synchronous default delivery, transformed order and
  identity, and error responses bypassing a transform that would panic.
- Remove after the controlled historical-header compatibility window has ended,
  or when upstream offers an equivalent hook.

## Retained: state-dependent pre-import validation

- Source: `42b56304227691327c44415262d23ff680a44ffb` (final narrowed implementation).
- v2.8.1 consensus pre-execution checks do not receive a state database. They
  cannot replace this hook for downstream rules that read the parent's post-state.
- Preserve the signatures of `ConfigureEvm::validate_block_pre_execution` and
  `Executor::validate_block_pre_execution`, their no-op defaults, `Either`
  forwarding and `BasicBlockExecutor` forwarding.
- Engine import passes the resolved sealed parent, child's EVM environment and
  parent pre-state before creating the serial block executor. The new v2.8.1 BAL
  parallel execution path performs the same check before spawning execution.
  This is the only additional wiring beyond the old patch.
- Staged execution resolves the parent once per range and then tracks each
  successfully executed block's sealed header. Validation runs against the batch
  executor's current state before `execute_one`; errors use the existing block
  execution error path. Replay, simulation and building do not invoke the hook.
- Tests use a rejecting config, inspect parent/environment and read pre-state,
  and panic if execution starts first. They cover serial/BAL rejection and batch
  executor/Either forwarding, rather than only the default no-op.
- Remove when upstream provides equivalent state-dependent import validation.

## Retained: canonical ancestor preparation and disk completion

- Sources: `d37ca9f9c783be40956b718e9de3f943a30671c3` and
  `cd3eb46b454925d6d86955f34ad7aacd71b56f5b`.
- v2.8.1 still changes `current_canonical_head` before loading the ancestor and
  publishes the ancestor without waiting for disk removal. Upstream #27247 and
  #27429 validate forkchoice markers/canonicality; they do not repair this order.
- Preserve: drain an earlier persistence operation; reconstruct the proposed
  ancestor and compute its disk reorg without changing the tracked head; set the
  tree head; remove/wait; publish the canonical in-memory view. Payload building
  and the FCU response follow publication. Advance/same-height loading also
  succeeds before setting the tree head.
- This is not a storage transaction: completion of an earlier save can evict
  persisted blocks, and failures after disk removal starts cannot roll it back.
  Preparatory reads can fail without stopping the engine. A persistence wait or
  completion error stops the engine before it handles another forkchoice update,
  even if the current requester has canceled.
  Existing safe/finalized semantics remain unchanged.
- Preserve the four regressions for ancestor reconstruction failure, disk-header
  preparation failure, same-height/advance loading failure, and waiting for disk
  completion before VALID/payload building. Adapt persistence fixtures to v2.8.1's
  separate block-data and state/trie frontiers.
- Remove when upstream supplies equivalent preparation and completion ordering.

## Retained: trie iterator seek boundary (#28264)

- Upstream source: `8572c88fe04fb2213d86f020ed9e72e612abb097`.
- Old fork source: `b4a77efea79928b82712669ac71eee0e5f878db5` (documentation: `368a9be6c18ce14b68cee0488c3f4f7efb83e0f3`).
- The upstream source is **not** an ancestor of v2.8.1. The baseline still skips
  hashed-cursor seeking when a deeper stored branch merely starts with the seek
  prefix, which can omit intervening hashed leaves from an incremental root.
- Apply the upstream commit unchanged, including its account/storage regression.
  Seek skipping is restricted to exact-prefix equality.
- Remove when the chosen upstream release includes #28264.

## Retained: certificate trust security update

- Source: `005acc083ccad7c6d76b28e2da8cbe7593cc3a14`.
- v2.8.1 locks `aws-lc-rs` 1.18.1, `aws-lc-sys` 0.45.0,
  `rustls-webpki` 0.103.15, and `webpki-{roots,root-certs}` 1.0.9. It has no
  runtime CA package floor. It therefore does not contain the old patch's
  equivalent package versions or image guard.
- Keep exactly the old patch's target versions: 1.18.2, 0.46.0, 0.103.16,
  1.0.10 and 1.0.10 respectively; preserve the new baseline's resolved dependency
  edges. These five trust package updates remain intact alongside the compatible
  CI follow-up updates below; the EVM dependency family is unchanged.
- Copy the old `Dockerfile.depot` runtime guard unchanged:
  `ca-certificates >= 20260816ubuntu0.24.04.1`, checked with Debian version
  comparison after installation on `ubuntu:24.04`. This minimum comes from the
  old DogeOS certificate-compromise patch, not an unrelated container change.
  It permits later security versions. Docker execution is a separate validation
  requirement from compiling the Rust TLS dependency graph.
- Remove when the chosen upstream base has equivalent trust packages and guard.

## Upstream nightly lint compatibility

- Initial source: the two `StateProviderFactory::state_by_block_hash` documentation
  links already present in the pristine v2.8.1 baseline.
- PR #25's clippy jobs `146405330932` and `146405330815`, running Rust
  1.102.0-nightly (`d25cb0721`, 2026-12-06), reject `[StateProvider]` under
  `clippy::doc_markdown` and `-D warnings`.
- The initial correction changes those links to inline-code links. Its focused
  validation passed `reth-storage-api --lib --all-features` Clippy with both
  Rust 1.99.1 and the exact CI compiler commit via `nightly-2026-12-07`, with
  `-D warnings` and explicit `-D clippy::doc_markdown`. A standalone lint probe
  reproduced the original errors and passed after correction. These checks ran
  on macOS/aarch64, not the complete Linux workspace CI.
- Subsequent CI exposed more instances of nightly lint incompatibility. The
  follow-up fixes documentation link formatting across affected modules and
  applies behavior-preserving source lint fixes, including `std::mem::take` when
  transferring the receipt buffer and borrowed string comparisons that avoid
  allocating in discovery and snapshot configuration tests.
- CI at `60a17131` also rejects the upstream `RpcServerArgs` Clap `Args` derive
  under `clippy::large_unopt_stack_frames` (job `146477665969`). Module-level
  expectations in `args::rpc_server` cover Clap's generated sibling implementation,
  which a type-level expectation does not cover. They use the legacy
  `clippy::large_stack_frames` name for older compilers and expect nightly's
  `renamed_and_removed_lints` diagnostic for that intentional alias. Rust 1.99.1
  emits neither diagnostic, so only this module allows
  `unfulfilled_lint_expectations` with a compiler-compatibility reason. Rust's own
  bootstrap uses an analogous module expectation for generated Clap code:
  <https://doc.rust-lang.org/nightly/nightly-rustc/src/bootstrap/core/config/flags.rs.html>.
  This handles a compiler-dependent unoptimized stack estimate; it does not fix
  stack allocation. All arguments, public APIs and runtime/protocol behavior
  remain unchanged, and this is not a security-gate exception.
- Lint enforcement remains enabled elsewhere. The nightly's existing
  `large_stack_frames` renamed-lint warning is nonfatal; the workspace lint
  configuration is unchanged.
- The recorded local lint validation passed on macOS/aarch64 with the existing `target-reth`
  cache, LLVM 22.1.8, dev/test debug information disabled and
  `RUSTFLAGS='-D warnings'`:
  - `reth-node-core --lib --all-features` Clippy on Rust 1.99.1 and the exact CI
    compiler via `nightly-2026-12-07` (`d25cb0721`).
  - Exact-nightly `cargo clippy --workspace --lib --examples --tests --benches
    --locked`, both with `--all-features` and with default features.
  - Rust 1.99.1: all 17 `args::rpc_server::tests` with all features and all 15
    `download::config_gen::tests` with default features.
  - Nightly rustfmt checks of both changed Rust files and `git diff --check`.
- Remove when the selected upstream base includes equivalent lint corrections.

## CI follow-up

The reported PR #25 CI results for head **`d8db066`** (the initial provider-link
correction) passed unit, integration, e2e and state tests, documentation, MSRV,
formatting, unused-dependency (`udeps`) and other build/lint checks. Clippy,
`cargo deny`, and external-service jobs failed and prompted this follow-up.
Those results belong to that head; the final local Clippy and focused test
results are recorded above. Remote CI for this final lint batch was pending when
recorded; the earlier passes do not validate this batch.

The compatible dependency updates preserve the five initial trust package updates
and the Reth v2.8.1 / revm 43.0.3 / alloy-evm 0.39.0 family:

- `libz-sys` 1.1.33 and `tokio` 1.53.3.
- `url` 2.5.9 and its `form_urlencoded` dependency 1.2.3.
- `zstd` 0.13.4 and 0.14.3, `zstd-safe` 7.4.0 and 8.2.0, and
  `zstd-sys` 2.1.2+zstd.1.5.7.

The workspace keeps the `zstd = "0.13"` compatibility range while this Reth
lockfile selects 0.13.4. The node's unchanged DA codec requires exact zstd
0.13.3; raising this manifest floor to 0.13.4 would prevent consumer resolution.
Reth's lockfile does not control the consumer lockfile. The node therefore retains
zstd 0.13.3 with updated zstd-safe/sys, leaving the independent high-level
`RUSTSEC-2026-0391` advisory unresolved. This batch makes no DA codec or protocol
change; that earlier dependency batch added no security-gate exception.

Historical finding before the accepted-risk decision below: these dependency
updates did not establish a passing security scan. Findings involving
`crypto-bigint` 0.5.5 and `curve25519-dalek` 4.1.3, plus `chrono`, `humantime` and
`pin-utils`, were not ignored or fixed by that earlier batch. The current policy
explicitly accepts those findings; the underlying issues remain unresolved.

Cyclops remains enabled by default for `paradigmxyz/reth`. Forks opt in with the
repository variable `CYCLOPS_AUDIT_ENABLED` set to `true`; `EVENTS_ARGS`,
`EVENTS_KEY` and `EVENTS_CERT` secrets are mandatory when enabled. Existing event
and caller gates still apply. A skipped Cyclops job is not a passed audit and
provides no security-scan evidence.

## Accepted advisory risks (current user decision, 2026-12-07)

For PR #25, the user explicitly chose to keep the current dependency stack and
add the exact advisory-ID exceptions below, superseding the earlier instruction
to keep these findings as blockers and add no ignores. This accepts security and
maintenance risk; it does not fix the underlying issues or demonstrate that
affected code is unreachable. The original four ignores remain unchanged.

| Advisory | Package / accepted risk | Removal criterion |
| --- | --- | --- |
| `RUSTSEC-2026-0387` | crypto-bigint 0.5.5: timing variability in intended constant-time arithmetic; retain the current dependency stack while deferring migration. | Upgrade all affected dependency paths to a patched release (currently >=0.7.6), or remove the package, then remove the ignore and rescan. |
| `RUSTSEC-2026-0620` | curve25519-dalek 4.1.3: incorrect scalar multiplication in the AVX-512 backend; retain the current stack while deferring the major upgrade. No backend mitigation is established by this exception. | Upgrade all affected dependency paths to a patched release (currently >=5.1.0), or remove the package, then remove the ignore and rescan. |
| `RUSTSEC-2026-0543` | chrono: unmaintained; accept maintenance risk while retaining current dependency compatibility. | Replace/remove all affected dependency paths, or confirm the advisory is withdrawn, then remove the ignore and rescan. |
| `RUSTSEC-2026-0542` | humantime: unmaintained; accept maintenance risk while retaining current dependency compatibility. | Replace/remove all affected dependency paths, or confirm the advisory is withdrawn, then remove the ignore and rescan. |
| `RUSTSEC-2026-0441` | pin-utils: unmaintained; accept maintenance risk while retaining current dependency compatibility. | Replace/remove all affected dependency paths, or confirm the advisory is withdrawn, then remove the ignore and rescan. |

This follow-up changes exactly `deny.toml`, `Cargo.lock` and
`UPSTREAM_PATCHES.md`. All other advisory, license, ban and source policy remains
intact. Production Rust, tests, workflows, genesis and protocol files are unchanged.
It does not create an exception for consumer DA zstd advisory `RUSTSEC-2026-0391`.
A passing scan under these exceptions means the configured policy passed, not
that the accepted vulnerabilities or maintenance risks were repaired.

The prior hosted CI observation reported successful Clippy, fmt, typos and crate checks;
only cargo-deny and its aggregates failed. Earlier CI results in this document remain
historical. No hosted rerun after this policy change is claimed.

### Historical local policy validation

With cargo-deny 0.20.2, the exact command
`cargo deny --locked --all-features --format json check all --hide-inclusion-graph`
exited **0** after the completed maintenance. Log:
`/tmp/reth-pr25-deny-doc-final.jsonl` (rerun after restoring the original syn
edge). Advisories, bans, licenses and sources
all reported zero errors. Warnings: 56 bans duplicate-version diagnostics,
one advisory diagnostic for yanked pin-project-lite 0.2.17, and one license
parse diagnostic for the deprecated SPDX identifier `LGPL-3.0`; sources had
zero warnings. The scan completed without the historical default-feature graph
panic; `--all-features` matches the shared CI default.

`RUSTSEC-2026-0649` and `RUSTSEC-2026-0650` are fixed by upgrading serde_json
from 1.0.151 to 1.0.157, with its checksum updated; neither advisory is ignored.
serde_json adds an edge to the already-present foldhash 0.2.0 package.
No other package version or dependency edge changes. The original
`data-encoding-macro-internal` 0.1.19 edge to syn 3.0.6 is retained and accepted
by `cargo metadata --locked --all-features --format-version 1` (exit 0).

The independent main rerun also passed: `/tmp/reth-pr25-deny-main.jsonl`
(before the syn-edge restoration), with zero errors in all four categories.

TOML parsing, exact ignore-delta/all-other-policy comparison against HEAD, and
`git diff --check` passed (exit 0). No full build or test run was completed for
this maintenance follow-up. The temporary regression work was not completed
and is not counted as passing. Earlier build/test and hosted CI results remain
historical; they do not validate the updated lockfile.

## Dropped: fixes already included upstream

Every full source SHA below passed:

```sh
git merge-base --is-ancestor <source-sha> d763342fa185e4e90ee79dc65f6a5706168b0bcb
```

These commits are part of the pristine baseline, so their old focused/backported
production hunks and accompanying fork-only tests are not reapplied. This also
avoids restoring compatibility code for the obsolete v2.0 APIs.

| Old patch | Old fork commit | Upstream source commit(s), all ancestors of v2.8.1 |
| --- | --- | --- |
| RocksDB synchronous writes | `90e08ba40db3bd45bfe07cd2a56cbea5efc3192e` | `3a136fc8c38221e060cbc31ef5c5fa345cf0e17a` |
| EIP-3607 empty-code sender validation | `04e5c6ff415a3e8d1e299d6419b3b31ac88f3a8e` | `62808bd060e4c7398e3fb6df93881950b1433b18` |
| Trie unwind revert ordering | `bb3122afa33df077840b7e303a84d9b0dc6841ef` | `05ba48120a0ce8d6beb65f0b2a7ad4710f4f2915` |
| Stale persisted forkchoice head | `bae995233a666a8f2d1ceb2029da062968bd4b39` | `444e867155c2a7a4c028e479ca7201b0b6871579` |
| Atomic forkchoice validation | `9b479e1d512310140d6c80a90332227ad3e2f04a` | `a120f00d47e43427816e2fe7e38229fabbb2db87` |
| RPC blocking IO bounds | `194b58bbf63a76457fd1b5c8a94360ff77947644` | `de401d9b403481fdfe86a6d1841f77d460f41fc9`, `f2d2bd23306801f7ba8f7380ab9740dead844c4a`, `b7a7a8a7295c4ea841d5960a7e39a473e7d7cebe`, `1f94488d1e42866d3f8280702a546d42a7b288af`, `e63ec720ac2d11d9ff8694e54b22ac88b9714381`, `e88a669b1be89ef335e457d5093f8be61fc293ac`, `055fafc723d1df096e551a14a80e76d2483e97fa` |
| Log subscription broadcast lag | `4033752a3c6f0e6dcafc9ade548008614101e47d` | `6e4009eed404816b3d33c2869e2022189af17df7` |
| Syncing subscription close | `5a291685f86e8a8cd87ef9e6a4aae1c2c5e145e6` | `d85d9deaef3b63161a339e2049f1917574eb1d2a` |
| Pending inbound throttle at capacity | `ae84948bc532e7fe04bfd8115d9256adaebfd339` | `bc98f383d23c68ccd3b9f067ba199e825eae737f` |
| P2P ping validation and pacing | `a9d2ae2289fe3a817e4b30d2c36bc14aee8690ad` | `20fab813c08ab9f5c7f7a2db1d3c304d717fe46c`, `ae81966b68e71028b9efeead3e4a9bcb38ffe049` |
| RLPx Hello identity check | `2030556c9e086d0d168c555ffc991feca0d346f2` | `1c6945c561d37a79857c97ee65c77338223ef639` |
| Trusted peer revocation | `5ef5240af4c216b63fce405fe55bca2ddb3ab8bc` | `b05e68db85fb29c4eaa707728171acb0fd0cd23d`, `f9858796a53be55d5861b13e0eb6b22d8af85f9e` |
| Bounded session queues | `09c6b809af6d7c2da35f48dd125924e8da793553` | `01cbe9bdada95a3267a6b75bd54b27b6452ab97a`, `dd637cefe1f79f6e4815a2389a36412296cde4ad`, `3a83ccc546bca3a90eb492fc0d115e6065aecb1a` |

The current implementations additionally confirm the relevant behavior:
RocksDB `write_options` enables sync; sender code checks accept `KECCAK_EMPTY`;
trie unwind computes revert data before unwinding hashed state; forkchoice
validation precedes mutation and rejects stale persisted headers; RPC tasks hold
permits and observe cancellation; subscriptions handle lag and sink closure;
network admission, ping validation/pacing, Hello identity, trusted revocation and
bounded protocol queues are present in their corresponding upstream modules.

The old EIP-3607 regression-only commit `972366a0bfc11cf6a0d5dc79d5e779cd81e32232` is not a separate production
patch. The old documentation commits, merge commits, release/changelog changes
and unrelated old branch history are likewise not migrated.


## Initial migration validation

The initial migration checks below use `cargo +1.99.1` and
`CARGO_PROFILE_DEV_DEBUG=0 CARGO_PROFILE_TEST_DEBUG=0`. Set `CARGO_TARGET_DIR`
to a dedicated build directory when reproducing these checks. Build and test
concurrency are limited to three.

```sh
cargo +1.99.1 nextest run --locked --build-jobs 3 -j 3 \
  -p reth-engine-tree -p reth-network -p reth-trie -p reth-evm -p reth-stages \
  --lib --retries 0 --no-fail-fast \
  -E 'package(reth-engine-tree) | test(fetch::tests) | test(node_iter) | test(execute::tests) | test(stages::execution::tests)'
```

The final run of the **initial migration validation** passed **298/298** tests
(481 outside the selected scope were skipped). This predates the CI follow-up
batch above and is not a current global validation claim:

- `reth-engine-tree`: 241 passed (all library tests).
- `reth-evm`: 1 passed (the selected regression group).
- `reth-network`: 44 passed (the selected regression group).
- `reth-stages`: 10 passed (the selected regression group).
- `reth-trie`: 2 passed (the selected regression group).

Also passed during initial migration validation:

- `cargo +1.99.1 clippy --locked -j 3 -p reth-engine-tree -p reth-network
  -p reth-trie -p reth-evm -p reth-stages --lib --tests -- -D warnings`.
  This compiles the affected libraries and test targets, including their TLS
  dependency graph.
- `cargo +1.99.1 check --locked -j 3 -p reth-evm --no-default-features`.
- `cargo +1.99.1 fmt --all --check`, with `RUSTFMT` selecting the installed nightly
  rustfmt, as required by the repository's unstable formatting options.
- `zepter run check`, `make lint-toml`, and `git diff --check`.
- `git merge-base --is-ancestor d763342fa185e4e90ee79dc65f6a5706168b0bcb HEAD`.
- Initial lockfile comparison: exactly the five certificate trust package
  versions above changed; there was no new package, EVM2 package, revm or
  alloy-evm version change. This comparison predates the additional compatible
  dependency updates in the CI follow-up and does not describe the current diff.

The first test builds exposed v2.8.1 fixture differences (`ForkchoiceUpdated`'s
`cause`, persistence frontiers, reconstructed-state errors and the existing
header-timeout reputation result). Those fixture expectations were adapted;
production behavior was not changed to accommodate the tests.

Not run during initial migration validation: full-workspace/all-feature CI,
binary release builds and container execution. Subsequent CI evidence is recorded
separately above. `docker info` did not respond within a 10-second timeout, so the
runtime CA package guard was not executed here. Its source is identical to the
old certificate patch; it still needs verification in a working Docker/Linux
environment before publishing an image. The Cargo build reports the baseline
future-incompatibility warning for `proc-macro-error2` 2.0.1.
