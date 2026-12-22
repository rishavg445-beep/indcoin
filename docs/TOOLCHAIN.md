# INDcoin toolchain compatibility decision

Last checked: 2026-12-19

## Proposed first-build toolchain

| Component | Proposed pin | Evidence and interpretation |
|---|---|---|
| Cosmos SDK | v0.55.2 | Latest stable core SDK release found on 2026-12-18. Its release notes identify an important security fix and recommend upgrading. |
| CometBFT | v0.40.1 | The SDK v0.55.2 module manifest requires CometBFT v0.40.0, while the SDK release notes explicitly say chains should also bump to v0.40.1. The official supported-version table lists the 0.40.x line. Use v0.40.1 as the proposed patch-level pin. |
| Go | 1.26.12 | SDK v0.55.2 declares `go 1.26.11` in its go.mod, so 1.26.12 satisfies that minimum within the same Go minor line. Go's official release history lists 1.26.12 as released 2026-12-08. Go 1.27.5 is newer, but it is not selected until the actual app scaffold is compiled against it. |

## Additional compatibility evidence checked on 2026-12-19

The official `cosmos/evm` v0.8.0 release notes identify a real Cosmos project release using Cosmos SDK v0.55.2, CometBFT v0.40.1 and minimum Go 1.26.12 together. Its release notes also record a dependency update explicitly bumping the SDK to v0.55.2 and CometBFT to v0.40.1. This independently corroborates that the proposed three-version combination is used by at least one upstream Cosmos application.

This is ecosystem-level compatibility evidence only. Cosmos EVM is a separate, much larger application with its own dependency graph and patches. It does **not** prove that an INDcoin scaffold compiles, nor does it resolve every transitive dependency or establish that INDcoin should import Cosmos EVM.

Source: https://github.com/cosmos/evm/releases/tag/v0.8.0 (release notes, released 2026-12-15; inspected 2026-12-19).

## Decision status

**PROPOSED — NOT YET BUILD-VERIFIED.**

This is a defensible starting set for the first scaffold, not proof that an INDcoin application has compiled. The exact app-level dependency graph and scaffold must be generated, formatted, built and tested in CI before these pins are marked VERIFIED. Do not silently replace the SDK's CometBFT dependency with a different major/minor line.

## Important release caveats

- Cosmos SDK v0.55.2 release notes call the release state-breaking and recommend a coordinated upgrade for existing chains. INDcoin has no chain state yet, but the warning reinforces that versions must be pinned before any persistent network is created.
- Cosmos SDK v0.55.2's own go.mod currently lists CometBFT v0.40.0, while its release notes recommend v0.40.1. The latter is the proposed app-level patch update; CI must prove the resolved module graph.
- The official Cosmos supported-version table lists Cosmos SDK 0.55.x and CometBFT 0.40.x as supported lines. This is line-level support, not a substitute for compiling this exact app.
- Ignite CLI has not been selected. Do not install an unverified latest Ignite version and assume it generates a compatible v0.55 application. Compare its generated output against the official SDK tutorial/template before choosing it.

## Primary sources checked on 2026-12-18

1. Cosmos SDK supported and retiring versions: https://docs.cosmos.network/sdk/latest/release-family
2. Cosmos SDK v0.55.2 release notes: https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2
3. Cosmos SDK v0.55.2 module manifest (Go and CometBFT requirements): https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/go.mod
4. CometBFT v0.40.1 release notes: https://github.com/cometbft/cometbft/releases/tag/v0.40.1
5. CometBFT v0.40.1 module manifest: https://github.com/cometbft/cometbft/blob/v0.40.1/go.mod
6. Official Go release history: https://go.dev/doc/devel/release
7. Cosmos SDK v0.55.2 README and tutorial pointers: https://github.com/cosmos/cosmos-sdk/tree/v0.55.2

## Next verification

Generate the smallest genuine Cosmos SDK application from the official v0.55.2-compatible example/template, add exact Go/SDK/CometBFT pins, and run `go version`, `go mod graph`, `go mod verify`, `go test ./...` and `go build ./...` in GitHub Actions. Only then promote the pins from PROPOSED to VERIFIED.


## Ignite scaffold generator assessment — 2026-12-21

Official Ignite documentation maps the v30.x.y CLI line to Cosmos SDK v0.55.x. Ignite v30.0.0 release notes say its generated chain template uses Cosmos SDK v0.55.0 and CometBFT v0.40.0, with Cosmos-specific commands under `ignite cosmos`. This is compatible at the SDK minor-family level with the proposed v0.55.2 target, but the generated template must be upgraded from its v0.55.0 baseline and verified.

Ignite is therefore the leading scaffold candidate, not yet a frozen toolchain dependency. The exact v30 patch release must be selected from official releases before invoking it. Do not use an unpinned installer or assume the generated project is already on SDK v0.55.2.

Sources:
- https://github.com/ignite/cli (official compatibility table)
- https://github.com/ignite/cli/releases/tag/v30.0.0
- https://docs.ignite.com/migration/v30.0.0

No generator was executed in this session. No source code, Go module or CI workflow was created; no build or tests were run.


## Ignite release availability correction — 2026-12-22

A fresh check of the official Ignite GitHub Releases API and release page found no release tagged `v30.0.0` (the API lookup returned 404). The latest numbered v30 release currently visible is `v30.0.0-rc.2`, and the repository also publishes a moving `nightly` prerelease. The v30 compatibility-family documentation remains valid, but it is not evidence that a stable Ignite v30.0.0 binary exists.

Decision: **do not pin or install Ignite v30.0.0**. Do not use the RC or nightly build for the INDcoin baseline without a separate explicit risk decision. The generator choice is therefore **BLOCKED pending a stable, immutable v30.x.y release and verifiable release assets/checksums**, or a verified official-SDK-only scaffold route. No scaffold command was executed.

Sources checked 2026-12-22:
- https://github.com/ignite/cli/releases (release listing; v30.0.0-rc.2 shown as latest numbered v30 release)
- https://api.github.com/repos/ignite/cli/releases/tags/v30.0.0 (404 — no matching published release)
- https://api.github.com/repos/ignite/cli/releases/tags/v30.0.0-rc.2 (release metadata and assets)
- https://github.com/ignite/cli (v30.x.y to Cosmos SDK v0.55.x compatibility table)

This corrects the earlier shorthand references to a stable v30.0.0 release. The Ignite v30 compatibility-family claim is retained; stable patch availability is not assumed.
