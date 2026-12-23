# INDcoin toolchain compatibility decision

Last checked: 2026-12-23

## Proposed first-build toolchain

| Component | Proposed pin | Evidence and interpretation |
|---|---|---|
| Cosmos SDK | v0.55.2 | Official stable release. Its release notes identify an important security fix and recommend upgrading. |
| CometBFT | v0.40.1 | SDK v0.55.2's module manifest requires v0.40.0, while the SDK release notes explicitly say chains should also bump to v0.40.1. A separate upstream Cosmos EVM v0.8.0 release uses SDK v0.55.2, CometBFT v0.40.1 and minimum Go 1.26.12 together. |
| Go | 1.26.12 | SDK v0.55.2 declares Go 1.26.11; Go 1.26.12 satisfies that minimum. Cosmos EVM v0.8.0 lists Go 1.26.12 as its minimum. |

## Compatibility interpretation

This is an ecosystem-supported candidate version set, not an INDcoin build result. The exact app-level module graph must be resolved and tested. In particular, retain the distinction between the SDK module's CometBFT v0.40.0 requirement and the SDK release note's recommendation to use v0.40.1 in chains. Do not claim the latter is proven for INDcoin until CI shows the resolved graph and compilation.

## Ignite generator status — checked 2026-12-23

Ignite's official v30 compatibility documentation maps v30.x.y to Cosmos SDK v0.55.x. Its v30 migration documentation and changelog describe v30.0.0 and the new `ignite cosmos` command namespace. However, the official GitHub Releases API lookup for `v30.0.0` and Git tag ref lookup both returned 404 on 2026-12-23. Therefore the existence of documentation/changelog entries must not be confused with a published stable release asset or source tag.

The exact `v30.0.0-rc.2` release and Git tag are present. Its release notes say its scaffold baseline is SDK v0.55.0 / CometBFT v0.40.0. It is not approved as the pinned INDcoin generator. It may be used only in a disposable CI experiment to inspect generated structure, with the RC status prominently recorded; any generated application must then be upgraded and tested against the selected SDK version before acceptance.

## Decision status

- Cosmos SDK / CometBFT / Go candidate: **IN PROGRESS — not INDcoin-build-verified**.
- Ignite v30 stable binary/source pin: **BLOCKED — no v30.0.0 release or tag found in official GitHub API on 2026-12-23**.
- Ignite v30.0.0-rc.2: **AVAILABLE FOR DISPOSABLE EVALUATION ONLY; NOT ACCEPTED AS THE PROJECT PIN**.
- Application scaffold, dependency graph, compilation and tests: **NOT STARTED**.

## Sources checked 2026-12-23

1. Cosmos SDK v0.55.2 release notes: https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2
2. Cosmos SDK v0.55.2 module manifest: https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/go.mod
3. Cosmos SDK supported release families: https://docs.cosmos.network/sdk/latest/release-family
4. Cosmos EVM v0.8.0 release notes (SDK v0.55.2, CometBFT v0.40.1, minimum Go 1.26.12): https://github.com/cosmos/evm/releases/tag/v0.8.0
5. Ignite compatibility table: https://github.com/ignite/cli
6. Ignite v30 migration guide: https://docs.ignite.com/migration/v30.0.0
7. Ignite v30 changelog: https://github.com/ignite/cli/blob/main/changelog.md
8. Ignite v30.0.0-rc.2 release: https://github.com/ignite/cli/releases/tag/v30.0.0-rc.2
9. Ignite v30.0.0-rc.2 Git tag: https://api.github.com/repos/ignite/cli/git/ref/tags/v30.0.0-rc.2
10. Ignite v30.0.0 release lookup (404): https://api.github.com/repos/ignite/cli/releases/tags/v30.0.0
11. Ignite v30.0.0 Git tag lookup (404): https://api.github.com/repos/ignite/cli/git/ref/tags/v30.0.0

## Next verification

Use a disposable GitHub Actions job to build the exact Ignite v30.0.0-rc.2 source tag, generate a temporary Cosmos SDK app, inspect its dependency graph, upgrade it to SDK v0.55.2 / CometBFT v0.40.1 as appropriate, then run formatting, dependency verification, tests and build. Do not automatically commit the generated output. If the RC cannot be built reproducibly, abandon it and continue with SDK-only manual wiring sourced from the v0.55.2 reference.
