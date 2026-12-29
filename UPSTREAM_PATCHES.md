# Kasei upstream patch queue

## Baseline

This experiment starts directly at `paradigmxyz/reth` branch `hegota-devnet-1`,
commit `5e8d676ad52e5846bf3775040c1975576bb1d055` (Reth 2.12.1).
The local branch is `codex/kasei-pq-fees`. It has no DogeOS v2.11 fork ancestry.
The previous patch queue is recorded at
`DogeOS69/reth@0d49e1a7227e1ec938ed67cbfbe3656061693c54`.

The base includes the upstream HASCLAIM inspector fix and the
`eth_createAccessList` regression. The experiment also includes
[Reth #29466](https://github.com/paradigmxyz/reth/pull/29466) at `315cfa32`.
When the block state proves the code hash unchanged, a balance change alone
does not invalidate a code dependency. Creators remain account dependencies.

Kasei retains the signing fixes from [Reth #29405](https://github.com/paradigmxyz/reth/pull/29405).
The interpreter base combines upstream `e92a2caa` with evm2 #19 (`a146d353`).
The reth-core devnet update at `2f8406f6` only changes its evm2 pin. The
workspace overrides that dependency with the combined interpreter and
keeps reth-core #11 for the matching Alloy #23 revision.

| Source | Revision |
| --- | --- |
| DogeOS69/evm2 base | `23386216d0b0f57fceeccd1039ad8fc196244ca2` |
| Rimeeeeee/alloy | `0fb9c05dafc92af0f3ac7836c8ba0d685894c111` |
| Rimeeeeee/eips | `f95280dda9c7cebea02fc6fe9c783a2780443e13` |
| Rimeeeeee/reth-core | `603466cf7f1e8c96b365fc305c51a77dd449bca0` |

The new revisions retain the payment checks from Reth #29369. Payment
approval checks payer balance before sender nonce overflow. Reth #29360
classifies invalid native proofs before the first frame as bad transactions.
State-dependent validation failures remain pool policy rejections.

[DogeOS69/evm2#1](https://github.com/DogeOS69/evm2/pull/1) builds on the
devnet-1 interpreter above. This branch pins `17d1e9e388749f5891223e435de67f18f3e28a7f`
for checked CREATE endowments and a default-zero frame fee hook. The adapter
can reserve DA fees from the approved payer inside signed `max_fee`. The
workspace patch redirects reth-core to the same interpreter.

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

Before the devnet-1 port, validated with Rust 1.100.0 on macOS:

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
