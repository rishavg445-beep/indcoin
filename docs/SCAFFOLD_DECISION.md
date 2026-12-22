# INDcoin application scaffold decision

Last checked: 2026-12-20

## Decision

Use the Cosmos SDK v0.55.2 source tag's `simapp` as a version-matched API and module-wiring reference, not as the INDcoin application itself and not as a dependency imported wholesale.

Why:
- The tagged SDK tree contains `simapp/app.go`, `simapp/genesis.go`, `simapp/upgrades.go`, `simapp/params/*`, and the `simapp/simd/cmd/*` command entry points.
- Its `simapp/go.mod` is a separate module named `cosmossdk.io/simapp`, declares Go 1.26.11, and directly requires CometBFT v0.40.0. This confirms the patch-level difference already recorded in TOOLCHAIN.md; the SDK release notes recommend chains bump CometBFT to v0.40.1.
- The SDK's SimApp README describes SimApp as a testing/educational application. Copying the full SimApp would import a large test-oriented application and broad module surface, rather than establish a deliberately small chain.

## Proposed first application shape

Create a new Go module at the repository root, with a small daemon command and application package. The first compile milestone should include only the SDK modules required for a basic native coin chain, with exact keeper and module wiring adapted from the tagged SDK reference and verified by CI. Add staking, distribution, slashing, governance and other modules deliberately, rather than silently inheriting every SimApp feature.

Likely initial files (to be confirmed against selected SDK APIs during implementation):
- `go.mod` and `go.sum`
- `cmd/indchaind/main.go` and `cmd/indchaind/root.go`
- `app/app.go`, `app/genesis.go`, and `app/params/*`
- `.github/workflows/ci.yml`

The exact package names, constructor signatures, module list and dependency versions are not frozen until the first real Go build passes.

## Chain identity configuration requirements

- Account and validator Bech32 prefixes must be deliberately configured as `ind`, `indpub`, `indvaloper`, and `indvaloperpub` where applicable; do not rely on defaults.
- Base denomination is `uind`; display denomination is `IND`; exponent is 6.
- Local chain ID: `indcoin-local-1`.
- Planned testnet chain ID: `indcoin-testnet-1`.
- Keep test genesis allocations clearly labelled as valueless local test balances.
- Do not create public genesis, real token allocations or launch a network in this scaffold task.

## Build and verification gates

1. Add the minimal Go module and application/daemon source.
2. Add CI pinned to the selected Go toolchain; run `gofmt`, `go mod verify`, `go test ./...`, and `go build ./...` as applicable.
3. Resolve the CometBFT v0.40.0 vs v0.40.1 selection from the actual module graph; record the selected result rather than forcing a version without checking.
4. Only after CI succeeds, mark the scaffold and toolchain VERIFIED. Committed source is not proof of compilation.

## Official version-matched references

- Cosmos SDK v0.55.2 source tree: https://github.com/cosmos/cosmos-sdk/tree/v0.55.2
- SimApp application wiring: https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/simapp/app.go
- SimApp genesis: https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/simapp/genesis.go
- SimApp daemon command: https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/simapp/simd/cmd/root.go
- SimApp module manifest: https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/simapp/go.mod
- SimApp usage notes: https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/simapp/README.md
- SDK v0.55.2 release notes: https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2

## Current status

**IN PROGRESS — scaffold not created or compiled.** This is a documented implementation decision, not a runnable application. The available GitHub connector can create/update repository files, but this run did not have a repository-local Go execution environment; therefore no generated scaffold, dependency resolution, formatting, compilation or tests can be claimed.


## Ignite CLI compatibility review — 2026-12-21

The official Ignite compatibility table maps Ignite CLI v30.x.y to Cosmos SDK v0.55.x. The v30.0.0 release notes state that its Cosmos SDK scaffold was upgraded to SDK v0.55.0 and CometBFT v0.40.0, and that Cosmos SDK commands now live under the `ignite cosmos` namespace. This makes Ignite v30 a viable scaffold generator for the selected SDK family, unlike older Ignite generations.

Important limitation: the Ignite v30 template baseline is SDK v0.55.0, not the proposed v0.55.2. A generated project must therefore be reviewed and explicitly upgraded to SDK v0.55.2, then have its CometBFT dependency graph resolved and tested. The compatibility table establishes family support; it does not prove the exact INDcoin output builds.

Proposed generator direction: use an exact pinned Ignite CLI v30 stable patch release (not an unpinned latest installer), scaffold into a temporary directory first, inspect the generated diff, then bring the reviewed source into this repository. Do not run a generator directly over existing files.

Official references:
- Ignite compatibility table: https://github.com/ignite/cli (Cosmos SDK compatibility section)
- Ignite v30.0.0 release notes: https://github.com/ignite/cli/releases/tag/v30.0.0
- Ignite v30 command migration: https://docs.ignite.com/migration/v30.0.0
- Current scaffold command reference: https://docs.ignite.com/nightly/cli-commands/cli-commands

Status: **VERIFIED as upstream compatibility evidence only**. Exact Ignite patch pin, generated output, SDK patch upgrade, Go module resolution, compilation and tests remain **NOT VERIFIED**.


## Release pin correction — 2026-12-22

The previous section referred to Ignite v30.0.0 as though it were a published stable release. A fresh official release lookup found no `v30.0.0` release (GitHub Releases API returned 404); the latest numbered v30 release listed is `v30.0.0-rc.2`, with a separate moving nightly prerelease. The v30.x.y compatibility mapping to Cosmos SDK v0.55.x remains documented upstream, but an RC/nightly binary is not accepted as INDcoin's pinned build generator.

Updated status: Ignite generator selection **BLOCKED** until a stable immutable v30.x.y release and its published assets/checksums can be verified. No Ignite binary was downloaded or run. The alternative is to implement from the official Cosmos SDK v0.55.2 tagged application APIs and validate entirely in GitHub Actions, but this requires carefully sourced complete module wiring before code is committed.

Sources checked 2026-12-22:
- https://github.com/ignite/cli/releases
- https://api.github.com/repos/ignite/cli/releases/tags/v30.0.0 (404)
- https://api.github.com/repos/ignite/cli/releases/tags/v30.0.0-rc.2
