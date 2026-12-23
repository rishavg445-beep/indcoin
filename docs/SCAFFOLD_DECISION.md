# INDcoin application scaffold decision

Last checked: 2026-12-23

## Decision

Do not hand-write a Cosmos SDK application from guessed constructor signatures, and do not copy the full SimApp into INDcoin. Use the official Cosmos SDK v0.55.2 source as the API reference. Use Ignite v30 only as a candidate generator after an isolated, reproducible template probe.

## Findings from the official sources

- The Cosmos SDK v0.55.2 tagged source contains SimApp and its daemon command as the version-matched application example. SimApp is a testing/educational application with a broad module surface, not a deliberately small starter to copy wholesale.
- The official SDK app-anatomy and app-wiring documentation describes runtime/depinject wiring and points to SimApp as the concrete example. The documentation does not provide a separate minimal v0.55.2 application repository/template that can safely be copied as a complete chain.
- Ignite's official v30 migration documentation describes the v30.0.0 command and template changes, and its changelog has a v30.0.0 section. However, the official GitHub Releases API lookup for tag v30.0.0 returned 404, and the Git tag ref lookup for v30.0.0 also returned 404 on 2026-12-23. Do not treat documentation/changelog text as proof that a stable binary or source tag is published.
- The official v30.0.0-rc.2 release and Git tag are present. Its release notes describe a Cosmos SDK v0.55.0 / CometBFT v0.40.0 template. This RC may be evaluated only in a disposable CI probe; it is not accepted as INDcoin's pinned production-development generator.

## Proposed first application shape

Create a new Go module at the repository root, with a small daemon command and application package. The first compile milestone should include only the SDK modules required for a basic native coin chain, with exact keeper and module wiring adapted from the tagged SDK reference and verified by CI. Add staking, distribution, slashing, governance and other modules deliberately, rather than silently inheriting every SimApp feature.

Likely initial files (to be confirmed against selected SDK APIs during implementation):
- go.mod and go.sum
- cmd/indchaind/main.go and cmd/indchaind/root.go
- app/app.go, app/genesis.go, and app/params/*
- .github/workflows/ci.yml

The exact package names, constructor signatures, module list and dependency versions are not frozen until the first real Go build passes.

## Chain identity configuration requirements

- Account and validator Bech32 prefixes must be deliberately configured as ind, indpub, indvaloper, and indvaloperpub where applicable; do not rely on defaults.
- Base denomination is uind; display denomination is IND; exponent is 6.
- Local chain ID: indcoin-local-1.
- Planned testnet chain ID: indcoin-testnet-1.
- Keep test genesis allocations clearly labelled as valueless local test balances.
- Do not create public genesis, real token allocations or launch a network in this scaffold task.

## Build and verification gates

1. In a disposable GitHub Actions job, check out the exact Ignite v30.0.0-rc.2 source tag and verify its documented build/install process before using it to generate a temporary chain. Do not commit generated source from this probe automatically.
2. Inspect the generated source and module manifest. Record the actual SDK, CometBFT, Go and IBC versions rather than assuming the template values.
3. If the generated structure is sound, upgrade the temporary app from its SDK v0.55.0 baseline to the selected SDK v0.55.2 and resolve CometBFT against v0.40.1.
4. Run gofmt, go mod tidy, go mod verify, go test ./... and go build ./... in CI. Preserve the full logs and exact module graph as evidence.
5. Only after the disposable probe succeeds should reviewed source be brought into the main branch and a normal CI workflow added.
6. Only after the committed application CI passes may the scaffold and toolchain be marked VERIFIED.

## Official references checked 2026-12-23

- Cosmos SDK v0.55.2 source tree: https://github.com/cosmos/cosmos-sdk/tree/v0.55.2
- SDK v0.55.2 SimApp application wiring: https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/simapp/app.go
- SDK v0.55.2 SimApp module manifest: https://github.com/cosmos/cosmos-sdk/blob/v0.55.2/simapp/go.mod
- SDK app anatomy / runtime wiring: https://github.com/cosmos/cosmos-sdk-docs/blob/main/docs/learn/beginner/00-app-anatomy.md
- SDK app wiring overview: https://github.com/cosmos/cosmos-sdk-docs/blob/main/docs/build/building-apps/01-app-go-di.md
- SDK v0.55.2 release notes: https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2
- Ignite v30 migration documentation: https://docs.ignite.com/migration/v30.0.0
- Ignite v30 changelog: https://github.com/ignite/cli/blob/main/changelog.md
- Ignite release listing: https://github.com/ignite/cli/releases
- Ignite v30.0.0-rc.2 release: https://github.com/ignite/cli/releases/tag/v30.0.0-rc.2
- Ignite v30.0.0-rc.2 source tag ref: https://api.github.com/repos/ignite/cli/git/ref/tags/v30.0.0-rc.2
- Missing stable v30.0.0 release lookup: https://api.github.com/repos/ignite/cli/releases/tags/v30.0.0 (404)
- Missing stable v30.0.0 source tag lookup: https://api.github.com/repos/ignite/cli/git/ref/tags/v30.0.0 (404)

## Current status

**IN PROGRESS — scaffold not created or compiled.** This is a documented implementation decision, not a runnable application. GitHub repository file access is available, but no Go shell or workflow-dispatch action is available in this run. No generated scaffold, dependency resolution, formatting, compilation or tests were performed.
