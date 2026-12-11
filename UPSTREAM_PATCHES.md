# Kasei upstream patch queue

## Baseline

This experiment starts directly at `paradigmxyz/reth` branch `hegota-devnet-0`,
commit `5f26a52e15d2dd52d823fc44ad76138868de2cd0` (Reth 2.12.1).
The local branch is `codex/kasei-hegota`. It has no DogeOS v2.11 fork ancestry.
The previous patch queue is recorded at
`DogeOS69/reth@0d49e1a7227e1ec938ed67cbfbe3656061693c54`.

The selected upstream baseline uses this dependency family:

| Source | Revision |
| --- | --- |
| Rimeeeeee/evm2 | `9678cbdf55c18aad0b7bee902043e511ba789cd6` |
| Rimeeeeee/alloy | `d63a3aaa21c33ae488f09e56641bc4303be43110` |
| Rimeeeeee/eips | `9e16adc80c86fb941b5ac51bbbcda50901e6e31a` |
| Rimeeeeee/reth-core | `306c376a3aff2a290eb6e2b3ee982fcf398667bb` |

The Kasei follow-up pins evm2 to
`DogeOS69/evm2@7a32544b8b7c1d559ee9436c951209f512fd7f1d`, based on the interpreter
revision above. It adds a default-zero frame fee hook so the DogeOS adapter can
reserve DA fees from the approved payer inside signed `max_fee`. A root patch
also redirects reth-core's original evm2 source to this same interpreter. Other
upstream dependency revisions remain unchanged. The hook and 42 frame tests are
in [evm2 PR #1](https://github.com/DogeOS69/evm2/pull/1).

These upstream sources supply experimental Frames, self-delegation and restricted
recovery support. Rebasing the infrastructure does not activate those features
on DogeOS or decide the Kasei fork schedule. Existing DogeOS opcode, precompile,
transaction and gas selection stays in the DogeOS adapter.

## Retained runtime patches

- Downloaded-header transformation (`3e90af44b4`), including task cancellation
  (`a5c9d8806d`). Transform successful responses after peer heuristics; preserve
  synchronous delivery when no transform is installed. Cancel abandoned response
  tasks and keep failures outside the transform path. Retain the newer upstream
  response-size and peer-rotation behavior.
- State-dependent pre-import validation (`c72803e475`). Validate against parent
  state before execution and receipt-root work in serial/BAL import and staged
  batches. Forward through `Either` and use the current batch cache. Witness
  capture also records pre-import validation reads.
- Canonical rewind preparation and disk completion (`c72803e475`,
  `498a13e885`). Finish prior persistence, reconstruct the ancestor and prepare
  disk removal before changing the tracked head. Complete removal before
  publishing the ancestor or acknowledging FCU. Persistence failure terminates
  the engine even if the requester has canceled.

A custom-node test factory also exposes the new unique in-memory writer so
DogeOS provider/pool regressions can use the same upstream state ownership model.

The engine changes are adapted to upstream's split `canonical`, `forkchoice`
and `persist` modules and its single-writer canonical-state API. The existing
regressions remain part of the patch queue. These patches can be removed when
upstream supplies equivalent hooks and ordering guarantees.

## Retained packaging and dependency patches

- Keep the compiler-compatible Clap stack-lint scope from `2b7116f444`; the
  upstream renamed lint is not recognized by Rust 1.100.
- Keep the Ubuntu runtime CA package minimum in `Dockerfile.depot`.
- Keep per-checkout LLVM installation in compact-codec CI, so the base and PR
  each use the LLVM version selected by their own lockfile.
- Keep the previous compatible `aws-lc-rs` 1.18.2 / `aws-lc-sys` 0.46.0 and
  `libz-sys` 1.1.33 selections. Upstream already has the previous serde_json,
  URL/form-encoding and Tokio floors.

## Patches absorbed or retired upstream

The receipt buffer `mem::take`, discovery/config-test allocation cleanups and
no-JS inspector lint handling now have upstream counterparts. Preserve those upstream implementations. The prior accepted
advisory IDs are already present upstream; no new advisory exception is added.
The Cyclops workflow no longer exists upstream, so its fork opt-in patch is not
reintroduced. Preserve the new upstream formatter/toolchain choices rather than
restoring the old fmt-only pin.

## Downstream integration

The `dogeos-reth` and `dogeos-evm2` Kasei branches pin this patch queue by full
commit SHA from `DogeOS69/reth`. Their root Cargo patches select the same upstream
dependency family. No sibling checkout is required for consumers. The initial
validation used sibling Cargo paths; downstream publication validates the pinned
remote sources as well.

## Validation

Validated with Rust 1.100.0 on macOS:

- `cargo check --locked -p reth-engine-tree -p reth-network -p reth-stages
  -p reth-evm --lib --tests`: passed.
- `cargo nextest run --locked -p reth-engine-tree -p reth-network -p reth-stages
  -p reth-evm --lib --retries 0 --no-fail-fast -E 'package(reth-engine-tree) |
  test(fetch::tests) | test(stages::execution::tests) | test(execute::tests)'`:
  346 passed, 548 filtered out.
- Clippy for those same packages with `--lib --tests -- -D warnings`: passed.
  The upstream workspace's renamed `large_unopt_stack_frames` lint emits a
  toolchain-compatibility warning on Rust 1.100.
- `cargo check --locked -p reth-evm --no-default-features`: passed.
- `cargo clippy --locked -p reth-provider --lib --features test-utils
  -- -D warnings`: passed for the custom-node writer test helper.
- `zepter run check` and `make lint-toml`: passed.
- Changed Rust files formatted and checked with `nightly-2026-10-31`.

These checks cover the ported hooks, rewind ordering/failures and header-transform
cancellation. They do not constitute a Kasei fork activation or a live devnet test.
Sibling node integration is documented in its own Kasei branch.

The later interpreter pin/source-unification change passed `cargo +1.100.0 check
--locked -p reth-evm`. The 346-test port suite above predates that dependency
follow-up; adapter and node integration validation is recorded in their PRs.
