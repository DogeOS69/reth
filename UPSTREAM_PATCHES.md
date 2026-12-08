# Upstream Patch Queue

## Phase B baseline and scope

Phase B is a clean ported patch queue directly on upstream Reth **v2.11.0**,
commit `b9abbcc1b982755baa9021e6874e2e58936ca65f` (annotated tag object
`5aa1de6209144cf839a7bbf1a3b40e4664685bff`). The base branch is
`reth-v2.11.0-base`. Existing PR #26 retains its published head branch name,
`codex/phase-b-reth-v2.11.0`, and is retargeted to `reth-v2.11.0-base`.
`codex/reth-v2.11.0-patch-stack` is only the local construction branch. The queue
at implementation head `c493a31` comprises five linear scoped patch commits
covering network, engine, lints, dependencies and CI, plus its audit-document
commit: six commits. The advisory-policy and lockfile follow-up below will become the
seventh linear commit when published. The v2.11.0 base is unchanged, with no
merge commits or A1 ancestry.

A1 head `4fd8493705` on `codex/reth-v2.8.1-minimal` and its pristine v2.8.1 base
`d763342fa185e4e90ee79dc65f6a5706168b0bcb` are historical source references only.
A1's audit and validation remain available in that head's version of this
document; its test and CI results do not establish Phase B validation.

At implementation head `c493a31`, the ported queue had exactly the same
production, test, Cargo manifest/lockfile and workflow blobs as former Phase B
head `37ceb59e2716219d0ae1246285f7c850c3f9fc05`; only this audit document differed.
With this follow-up, the differences are `deny.toml`, `Cargo.lock` and
`UPSTREAM_PATCHES.md`. Production Rust, tests and workflows remain unchanged.
Historical build/test evidence below does not validate the changed advisory
policy or lockfile, or claim a hosted CI rerun of the new history.

Existing downstream pins at adapter `0b8460` and node `7e6f560` select the
`c493a31` implementation and remain unchanged. Reth's root lockfile and advisory
policy do not propagate to consumers, so this follow-up requires no downstream
pin changes; downstream files are outside its scope.

The final fork diff is measured against v2.11.0, rather than treating the upstream
release changes as custom patches. It retains downloaded-header transformation,
state-dependent import validation, canonical rewind preparation and disk
completion, runtime certificate packaging, compatible dependency/security fixes,
and the applicable A1 lint and fork-CI corrections. It adds no DogeOS protocol,
core, guest, or vendored libmdbx changes.

The EVM migration comes entirely from the official release: workspace evm2,
evm2-inspectors and evm2-jit use revision
`66687c18b34d3bdbb899f5eb7605070615c03475`; the upstream Cargo source patch uses
`https://github.com/DaniPopes/evm2` for the `https://github.com/alloy-rs/evm2`
source. The reth-core crates retain revision
`275ce4cf5befeb9f1e8acd935ff2882d2d25fc61`. These aliases, patches and source
identities match upstream exactly. No downstream EVM fork is substituted.

## Retained: downloaded-header transformation

- Original source: `f851224ee9aaf21c76a14e844cbd12d9756f5f3b`.
- v2.11.0 still has no equivalent asynchronous downloaded-header hook. Keep
  `NetworkConfig::header_transform` and
  `reth_network::transform::header::HeaderTransform<H>`.
- Raw-response peer heuristics and follow-up scheduling run first. Transform only
  successful downloaded-header responses before downloader validation/persistence.
  The default remains synchronous; errors bypass transformation. Header count and
  order remain the adapter's contract. Serving responses are unchanged.
- Spawn transformations in the caller's tracing span. `StateFetcher` owns the
  transform tasks, skips closed downloader responses and cancels pending `map`
  futures when the downloader cancels or the fetcher shuts down. Rollup's
  `spawn_blocking` Rayon work can keep running after `map` is dropped. Stopping
  work that has already started requires cooperation from the adapter. The only
  additional dependency edge is the existing workspace `async-trait` in
  `reth-network`.
- Preserve A1's exact regressions for synchronous default delivery, transformed
  order and identity, and error bypass of a transform that would panic.
- Remove after the historical-header compatibility window or an upstream equivalent.

## Retained: state-dependent import validation

- Original source: `42b56304227691327c44415262d23ff680a44ffb`.
- v2.11.0's consensus `validate_block_pre_execution` receives no state database and
  cannot replace downstream checks that read the parent's post-state.
- `ConfigureEvm` retains this no-op-by-default hook:

  ```rust,ignore
  fn validate_block_pre_execution<DB: reth_evm::Database>(
      &self,
      db: &mut DB,
      env: &EvmEnvFor<Self>,
      parent_hash: B256,
      parent: &SealedHeader<HeaderTy<Self::Primitives>>,
  ) -> Result<(), BlockExecutionError>;
  ```

- `reth_evm::Database` now re-exports `evm2::evm::Database`. Its typed error is an
  `Error + Send + Sync + 'static`. Reads use `get_account(&Address)`,
  `get_code_by_hash(&B256)`, `get_storage(&Address, &evm2::interpreter::Word)` and
  `get_block_hash(&Word)`. The native environment uses `EvmEnv::block_env()`;
  `EthEvmEnv` exposes `block`, whose number is `u64`.
- Engine serial import supplies the resolved sealed parent, child's environment
  and parent state before creating the EVM/executor or receipt-root task. BAL
  import does the same before receipt-root task creation or execution worker
  launch. Transaction conversion and cache prewarming may already be running;
  they do not execute or commit the block.
- `Executor::validate_block_pre_execution(block, parent)` retains its default
  no-op, `Either` forwarding and `BasicBlockExecutor` forwarding. The latter now
  passes `&mut batch_database`, evm2's `CacheDB<Db<DB>>`, so reads include previously
  executed blocks in the same batch. It must not read the original backing
  provider directly.
- Staged import loads the initial parent once per range and advances it after
  each successfully executed/validated block. It validates before `execute_one`
  and propagates failures through `StageError::Block` with an execution error.
  Replay, simulation and block building do not invoke this hook. Callbacks may
  read/cache state but must not change it.
- A1's rejecting serial/BAL test and both-arm batch/Either forwarding test remain,
  adapted to the native environment, transaction types and typed database reads.
  The Phase B staged regression rejects both the first and second block in separate
  runs. It checks the exact parent/hash/environment, nonzero initial account
  state, and block one's reward visible through the batch cache before block two.
  Rejection must precede executor creation, and the exact error must propagate.
- Remove when upstream provides equivalent state-dependent import validation.

## Retained: canonical rewind preparation and disk completion

- Original sources: `d37ca9f9c783be40956b718e9de3f943a30671c3` and
  `cd3eb46b454925d6d86955f34ad7aacd71b56f5b`.
- v2.11.0 still changes the tracked head before ancestor reconstruction and
  publishes the ancestor before disk removal completes. Its forkchoice marker
  and canonicality checks do not repair this ordering.
- Drain an earlier persistence operation; reconstruct the proposed ancestor and
  calculate its disk reorg without changing the tracked head; install the tree
  head; remove/wait; publish the canonical in-memory view. A VALID response and
  payload building follow publication. Advance/same-height loading likewise
  succeeds before changing the tracked head.
- This is not a storage transaction: finishing an earlier save can evict persisted
  blocks, and failures after removal starts cannot roll back disk mutations.
  Preparatory reads can fail without stopping the engine. A persistence wait or
  completion error stops the engine before it handles another forkchoice update,
  even if the current requester has canceled.
  Safe/finalized semantics are unchanged. The engine thread waits on the existing
  dedicated persistence service; this patch does not add a new timeout/shutdown API.
- Preserve all four A1 regressions: ancestor reconstruction failure, disk-header
  preparation failure, advance/same-height load failure, and disk completion
  before acknowledging the FCU or starting payload building. Existing persistence
  fixtures retain separate block-data and state/trie frontiers.
- Remove when upstream supplies equivalent preparation and completion ordering.

## Dropped from the fork diff: trie seek backport is upstream

Source `8572c88fe04fb2213d86f020ed9e72e612abb097` (#28264) is an ancestor of v2.11.0,
although it was absent from v2.8.1. `crates/trie/trie/src/node_iter.rs` matches
pristine v2.11.0: skipping a hashed-cursor seek requires exact-prefix equality,
not merely a deeper branch starting with the prefix. The account/storage
`inserted_leaf_before_deeper_stored_branch_is_included` regression is also
identical upstream. No test was deleted; the A1 production fix and regression
now contribute zero custom diff.

The fixes already upstream in A1 remain upstream: synchronous RocksDB writes,
EIP-3607 empty-code senders, trie unwind revert ordering, forkchoice atomicity and
stale persisted-head handling, RPC cancellation/permits, subscription close/lag,
and network identity, trust, ping, throttling and queue bounds. Their full source
SHA audit is preserved in A1's document; obsolete v2.0 adapters are not restored.

## Retained: certificates and compatible security updates

- Keep A1's `Dockerfile.depot` runtime guard requiring
  `ca-certificates >= 20260816ubuntu0.24.04.1` after installation on Ubuntu 24.04.
  Debian version comparison permits later security versions. Runtime Docker/Linux
  verification remains separate from compiling the Rust TLS graph.
- v2.11.0 already locks `rustls-webpki` 0.103.16 and webpki roots/root-certs 1.0.10.
  Retain A1's `aws-lc-rs` 1.18.2 / `aws-lc-sys` 0.46.0 instead of upstream's
  1.18.1 / 0.45.0; retain `libz-sys` 1.1.33, `url` 2.5.9 and `form_urlencoded`
  1.2.3. Keep the A1 workspace tokio/url floors; tokio 1.53.3 is already locked
  upstream. Cargo normalizes upstream's stale `data-encoding-macro-internal`
  syn edge and tempfile getrandom edge to the published manifests without
  changing those package versions.
- Use upstream's zstd 0.14.3 family (zstd-safe 8.2.0, zstd-sys
  2.1.2+zstd.1.5.7); there is no A1 zstd 0.13 adapter in this release. This does
  not update or validate the consumer node's independently pinned DA codec.
- Upstream migrated to curve25519-dalek 5.0.0. The patched 5.1.0 resolves within
  the existing constraints with no other package version changes, so Phase B
  updates that lock entry. This is not the deferred A1 cross-major migration.
- Historical policy at `c493a31`: remove v2.11.0's newly inherited ignores for
  `RUSTSEC-2026-0387` (crypto-bigint) and `RUSTSEC-2026-0441` (pin-utils), retaining
  only the four existing A1 exceptions. The explicit user decision below
  supersedes that earlier no-new-ignores policy.
- The historical Phase B all-feature advisory scan, including curve25519-dalek 5.1.0, exits 1
  with four errors: `RUSTSEC-2026-0543` (chrono 0.4.45), `RUSTSEC-2026-0387`
  (crypto-bigint 0.5.5), `RUSTSEC-2026-0542` (humantime 2.4.0), and
  `RUSTSEC-2026-0441` (pin-utils 0.1.0), plus a yanked `pin-project-lite` 0.2.17 warning. The curve25519-dalek
  advisory is resolved by 5.1.0. The crypto-bigint and unmaintained-dependency
  migrations remained deferred; the security gate failed under that historical
  policy without new ignores. Evidence: `reth-advisories-curve51.jsonl` in the task directory.
- The default-feature scan panics in cargo-deny's krates 0.21.2 while resolving
  alloy-genesis's serde-bincode-compat. The all-feature scan completes and is the
  available advisory evidence. Neither a tool panic nor skipped Cyclops means
  that the security gate passed.

## Accepted advisory risks (current user decision, 2026-12-07)

For PR #26, the user explicitly chose to keep the current dependency stack and
add the exact advisory-ID exceptions below, superseding the earlier instruction
to keep these findings as blockers and add no ignores. This accepts security and
maintenance risk; it does not fix the underlying issues or demonstrate that
affected code is unreachable. The original four ignores remain unchanged.

| Advisory | Package / accepted risk | Removal criterion |
| --- | --- | --- |
| `RUSTSEC-2026-0387` | crypto-bigint 0.5.5: timing variability in intended constant-time arithmetic; retain the current dependency stack while deferring migration. | Upgrade all affected dependency paths to a patched release (currently >=0.7.6), or remove the package, then remove the ignore and rescan. |
| `RUSTSEC-2026-0543` | chrono: unmaintained; accept maintenance risk while retaining current dependency compatibility. | Replace/remove all affected dependency paths, or confirm the advisory is withdrawn, then remove the ignore and rescan. |
| `RUSTSEC-2026-0542` | humantime: unmaintained; accept maintenance risk while retaining current dependency compatibility. | Replace/remove all affected dependency paths, or confirm the advisory is withdrawn, then remove the ignore and rescan. |
| `RUSTSEC-2026-0441` | pin-utils: unmaintained; accept maintenance risk while retaining current dependency compatibility. | Replace/remove all affected dependency paths, or confirm the advisory is withdrawn, then remove the ignore and rescan. |

PR #26 adds only these four exceptions. curve25519-dalek is already fixed at
5.1.0 and has no `RUSTSEC-2026-0620` exception here.

This follow-up changes exactly `deny.toml`, `Cargo.lock` and
`UPSTREAM_PATCHES.md`. All other advisory, license, ban and source policy remains
intact. Production Rust, tests, workflows, genesis and protocol files are unchanged.
It does not create an exception for consumer DA zstd advisory `RUSTSEC-2026-0391`.
A passing scan under these exceptions means the configured policy passed, not
that the accepted vulnerabilities or maintenance risks were repaired.

The prior hosted CI observation reported successful Clippy, fmt, typos and crate checks;
only cargo-deny and its aggregates failed. Earlier CI results below remain
historical. No hosted rerun after this policy change is claimed.

### Current local policy validation

With cargo-deny 0.20.2, the exact command
`cargo deny --locked --all-features --format json check all --hide-inclusion-graph`
exited **0** after the completed maintenance. Log:
`/tmp/reth-pr26-deny-exceptions.jsonl`. Advisories, bans, licenses and sources
all reported zero errors. Warnings: 73 bans duplicate-version diagnostics,
one advisory diagnostic for yanked pin-project-lite 0.2.17, and one license
parse diagnostic for the deprecated SPDX identifier `LGPL-3.0`; sources had
zero warnings. The scan completed without the historical default-feature graph
panic; `--all-features` matches the shared CI default.

`RUSTSEC-2026-0649` and `RUSTSEC-2026-0650` are fixed by upgrading serde_json
from 1.0.151 to 1.0.157, with its checksum updated; neither advisory is ignored.
In B, the lockfile diff changes only serde_json's version and checksum; no
other package version or dependency edge changes.

The independent main rerun also passed: `/tmp/reth-pr26-deny-main.jsonl`,
with zero errors in all four categories.

TOML parsing, exact ignore-delta/all-other-policy comparison against HEAD, and
`git diff --check` passed (exit 0). No full build or test run was completed for
this maintenance follow-up. The temporary regression work was not completed
and is not counted as passing. Earlier build/test and hosted CI results remain
historical; they do not validate the updated lockfile.

## Retained: applicable A1 lint and fork CI corrections

Preserve A1's behavior-neutral discovery string comparison, receipt-buffer
`mem::take`, snapshot-test string comparisons and generated-Clap stack-lint
compatibility. A1's downloader, P2P, RPC bundle and StateProvider documentation
corrections already match v2.11.0 and add no fork diff. Public APIs, runtime rules
and lint enforcement outside the generated-Clap module are unchanged.

The RPC JS-interrupt adapter uses a mutable inspector binding only with the
`js-tracer` feature. The unmodified v2.11.0 parameter is unnecessarily mutable
without that feature and fails the focused `-D warnings` Clippy check. A
feature-gated local mutable binding preserves interruption behavior when JS is
enabled and needs no lint suppression.

Pin the fmt job in `.github/workflows/lint.yml` to `nightly-2026-10-31`, the
same toolchain as upstream Clippy. The unpinned newer nightly changes hundreds
of unrelated return-statement semicolons despite the repository configuration.
The pinned formatter passes the complete tree without those source changes.

Cyclops remains enabled for `paradigmxyz/reth`; forks opt in through
`CYCLOPS_AUDIT_ENABLED=true` and must supply `EVENTS_ARGS`, `EVENTS_KEY` and
`EVENTS_CERT`. Existing event/caller gates remain. A skipped job supplies no
security audit evidence.

### Compact codec CI follow-up

Historically, PR #26 at `d0413bccbc0c08829ae42f4d9bc65d8ddddedb51`, atop A1 PR #25,
failed in compact-codec job `146515099110` at **Generate compact vectors**:
the A1 base's `llvm-sys` 221.1.0 could not find native Polly. Installing HEAD's
LLVM 23 before checking out the base left LLVM 22's runner libraries incomplete.

The ported workflow preserves HEAD's two Ubuntu LLVM installer scripts in
`RUNNER_TEMP` before checking out the base. It reads the base's `Cargo.lock` to
derive LLVM's major and invokes the preserved selective installer with that
explicit version. It installs the matching development libraries and Polly,
exports the version-specific `LLVM_SYS_*_PREFIX` and `LLVM_CONFIG_PATH` through
`GITHUB_ENV`, and selects the matching compiler/tool aliases. For the historical
A1 base, `221.1.0` selected LLVM 22 and `LLVM_SYS_221_PREFIX`. It never runs A1's
old `llvm.sh all` installer, whose LLDB Python packages conflict across versions.
After checking out the PR again, the normal HEAD helper installs LLVM 23 and
restores its prefix/config and tool aliases before **Read vectors**. Each side
therefore builds with its own toolchain. JIT, both codec compatibility commands,
fixtures and expectations are unchanged by that CI correction. The current
`reth-v2.11.0-base` and patch-queue head both select LLVM 23; the LLVM 22/23
mismatch describes the historical A1-based comparison only.

Historical local follow-up validation passed YAML parsing, `bash -n` for all
five workflow run steps, unchanged codec-command/order assertions and
`git diff --check`. A temporary mock ran the actual preserved HEAD helpers
against A1's and HEAD's
lockfiles with `sudo`, apt and system-symlink writes intercepted: LLVM 22/Polly,
`LLVM_SYS_221_PREFIX`, LLVM 23/Polly restoration, `LLVM_SYS_231_PREFIX`, config
paths, all five tool aliases and vector retention passed. The then-HEAD/main
lockfile also selected LLVM 23 when used as the base. `actionlint` and `shellcheck` are not
installed and were skipped. No real apt installation or Cargo build ran on this
macOS host. Subsequently, compact-codec run `47787886806` **passed** on former
head `37ceb59e2716219d0ae1246285f7c850c3f9fc05`. This is historical hosted
success on the former lockfile with unchanged production Rust, tests and
workflows; it does not validate the updated lockfile or advisory policy, or
represent a rerun of the new patch-queue history.

## Phase B validation (historical implementation evidence)

The results in this section were obtained on the former Phase B tree, culminating
in head `37ceb59e2716219d0ae1246285f7c850c3f9fc05`; they were not rerun for this
history rebuild or the accepted-risk policy follow-up. Main confirmed that
`c493a31` differed from that head only in `UPSTREAM_PATCHES.md`; this follow-up
also changes `deny.toml` and `Cargo.lock`, leaving production Rust, tests and
workflows unchanged. The recorded results do not validate the updated lockfile.

The recorded local checks below use Rust 1.100.0, `CARGO_BUILD_JOBS=3`,
`CARGO_PROFILE_DEV_DEBUG=0`, `CARGO_PROFILE_TEST_DEBUG=0` and
`CARGO_TARGET_DIR="$PWD/target"`, except formatting, which uses the pinned
nightly. Run from the Reth checkout:

```sh
cargo +1.100.0 nextest run --locked --build-jobs 3 -j 3 \
  -p reth-engine-tree -p reth-network -p reth-stages -p reth-evm \
  -p reth-trie -p reth-discv5 --lib --retries 0 --no-fail-fast \
  -E 'package(reth-engine-tree) | test(fetch::tests) | test(node_iter) | test(execute::tests) | test(stages::execution::tests) | package(reth-discv5)'
cargo +1.100.0 check --locked -j 3 -p reth-evm --no-default-features
cargo +1.100.0 clippy --locked -j 3 -p reth-evm -p reth-engine-tree -p reth-stages \
  --lib --tests -- -D warnings
cargo +1.100.0 check --locked -j 3 -p reth-rpc --lib --features js-tracer
cargo +nightly-2026-10-31 fmt --all --check
zepter run check
make lint-toml
git diff --check
git diff --cached --check
```

- **323/323 tests passed in the recorded run**, 498 outside the selection skipped: engine-tree 244,
  network fetch 44, discv5 19, staged execution 11, EVM execute 3, trie iterator 2.
  This builds all six library test targets and their dependency graph. All A1
  header-transform, pre-import validation and canonical-rewind regressions pass,
  as does the Phase B staged current-batch-state regression.
- The no-default-features check passes. Upstream trie-common emits six warnings
  about unused/unreachable-public lazy trie input helpers in this feature set.
- Pinned full-tree rustfmt, zepter, TOML formatting and both whitespace checks
  pass. No unrelated source formatting was retained.
- The historical upstream source/patch identity comparison passed; A1 and Phase B
  advisory settings matched then. The current accepted exceptions differ because
  Phase B already fixes curve25519-dalek. Trie fix ancestry and zero custom trie
  diff are verified.
- Focused `reth-evm`, `reth-engine-tree` and `reth-stages` library/test Clippy
  passes with `-D warnings` after the scoped RPC JS-interrupt binding fix above.
  The `reth-rpc --lib --features js-tracer` check also passes, compiling the
  feature-gated mutable binding and interrupt attachment path.
  The existing proc-macro-error2 2.0.1 future-incompatibility warning remains.
  No full-workspace Clippy or full-workspace tests were run.
- The historical final security command was
  `cargo deny --locked --all-features --format json check advisories --hide-inclusion-graph`.
  It exited **1** with the four advisory errors and yanked-package warning detailed
  above. It was an explicit security blocker under the earlier no-new-ignores
  policy, superseded by the accepted-risk decision above.
- The historical read-only hosted CI observation for former head `37ceb59` is
  **30 SUCCESS / 8 SKIPPED / 3 FAILURE**. Compact-codec run `47787886806` passed,
  and all remaining build/test checks passed. The three failures were the
  cargo-deny scanner and its nested and top-level aggregates; the four advisory
  findings above were unresolved and no new ignores had been added at that time.
  These are results for the former head, not hosted validation of the rebuilt history.
- Related historical consumer observations: node head `319794a25` had workspace
  SUCCESS in CI run `47790663630`, and adapter head `bf56` was green. These do
  not establish validation of future downstream pin updates.
- Container/runtime CA guard execution, release binaries and consumer node/DA
  integration were not validated by the recorded local checks. Hosted skips
  supply no additional validation evidence.

Focused command logs and the exact fork-diff path list are under the ignored
`target/phase-b-validation/` directory. They are local evidence, not source changes.
