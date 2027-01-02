# INDcoin — Build Control & Progress Log

Last updated: 2026-12-29
Repository: https://github.com/rishavg445-beep/indcoin
Default branch: main

## Purpose

This file is the durable handover record for every INDcoin development session, including scheduled ChatGPT runs. Read this file and the linked project documents before making changes. Update this file after every meaningful development session and commit the update to GitHub.

This project aims to build a real, independently verifiable Cosmos SDK / CometBFT blockchain, not merely an ERC-20-style token or a mock demonstration.

## Confirmed project decisions

- Project name: INDcoin
- Native coin ticker: IND
- Base denomination: uind
- Precision: 6 decimal places (1 IND = 1,000,000 uind)
- Address prefix: ind
- Local chain ID: indcoin-local-1
- Future testnet chain ID: indcoin-testnet-1
- Consensus: Proof of Stake
- Framework: Cosmos SDK
- Consensus engine: CometBFT
- Implementation language: Go
- Wallet frontend: React / TypeScript / CosmJS (later stage)
- Development must prefer free/open-source tooling and free tiers where practical.
- User is nontechnical and needs simple, honest progress reports.
- Do not modify unrelated repositories.

## Proposed transaction fee policy (not yet implemented or technically validated)

Recommended starting policy:
- 90% of collected transaction fees to validator/staking distribution.
- 10% to a transparent community treasury.
- Fees should be low, predictable, visible before signing, and denominated in uind.
- No hidden charges or discretionary individual fee changes.
- The precise Cosmos SDK fee collector, distribution module, community pool and validator reward mechanics must be checked against the selected SDK version. Do not assume a simple split is automatically supported; implement and test the intended behavior.
- The exact minimum fee / gas-price policy remains to be designed and documented after measuring transaction gas.

## Current verified state (2026-12-18)

The following documentation files were previously created and verified in this repository:
- README.md
- docs/CHAIN_SPEC.md
- docs/ROADMAP.md
- SECURITY.md
- .gitignore

No runnable Cosmos SDK chain application has been scaffolded or built yet.
No local network, validator set, wallet, explorer, public testnet or mainnet exists yet.
No real IND coins exist or are available to the public.
The project is at the documentation / planning stage.

## Build stages and indicative 30-day sprint

The 30-day target is an ambitious development sprint, not a promise of a production-ready mainnet. The likely achievable target depends on free-tier limits, build/test results, compatibility, and available execution environments.

1. **Foundation and compatibility**
   - Verify official Cosmos SDK, CometBFT, Go and scaffolding compatibility from authoritative current sources.
   - Choose and pin a compatible version set.
   - Decide whether official SDK scaffolding or Ignite is safer and better maintained for that version.
   - Record source links and rationale.

2. **Runnable chain application**
   - Scaffold the actual Go application.
   - Configure chain name, chain IDs, uind, six decimal display precision and ind address prefix.
   - Add genesis / local development configuration.
   - Add reproducible build instructions and CI.
   - Compile and run tests; never mark complete without evidence.

3. **Local network and transaction tests**
   - Start a local single-node development network using documented commands or automated CI.
   - Create test accounts and fund them only with clearly labelled local test genesis allocations.
   - Test signed transfers, insufficient balances, invalid signatures, fees, and chain restart.
   - Verify the proposed 90/10 fee policy or revise it based on actual module behavior and test evidence.

4. **Wallet**
   - Build a simple responsive wallet frontend.
   - Create/import wallet securely; never transmit or log mnemonic/private keys.
   - Show balances, receive address/QR, send form, fee estimate and transaction status.
   - Connect only to a clearly labelled local/test network initially.

5. **Explorer and public testnet preparation**
   - Add public read-only block/transaction/account views.
   - Prepare testnet genesis, validator instructions, monitoring and backups.
   - Ensure at least multiple independent operators can participate before calling it decentralized.

6. **Testnet, security and launch readiness**
   - Run public testnet only when infrastructure and safeguards exist.
   - Test upgrades, outages, state recovery, spam resistance and validator failures.
   - Arrange independent security review and Indian legal/regulatory review before commercial launch.
   - Mainnet is a separate go/no-go decision. Do not promise it will be ready within 30 days.

## Rules for every scheduled development run

1. Read this file, README.md, docs/CHAIN_SPEC.md, docs/ROADMAP.md and SECURITY.md first.
2. Inspect the current GitHub repository state; do not rely only on old conversation context.
3. Check official documentation/release notes when versions, commands or security-sensitive behavior may have changed.
4. Choose one small, concrete next development task that fits the available tools and time.
5. Make actual repository changes when possible. Prefer small, reviewable commits.
6. Run available tests/builds. If a test cannot be run, say so clearly and do not claim it passed.
7. Update the Session log below with date, work completed, files changed, commit SHA, tests/evidence, blockers, and the next exact task.
8. Commit the updated log in the same session as the code change where practical.
9. Never overwrite user work: fetch the latest file before updating; preserve existing content and current blob SHA.
10. Never put secrets, private keys, mnemonics, credentials or API tokens in GitHub.
11. Never use paid services or create costs. If a free tier is insufficient, stop and explain alternatives.
12. Never claim the chain is live, decentralized, secure, exchange-listed or usable with real money unless that is independently demonstrated.
13. If GitHub or other required tools are unavailable in a scheduled run, do not pretend to have edited files. Report the blocker and leave the repository unchanged.
14. If user approval, a new account, paid resource, legal decision or irreversible action is required, stop and ask.

## Automation workflow (updated 2026-12-18)

- ChatGPT Scheduled Task: **Build INDcoin Daily**; enabled for 30 daily sessions, with a flexible evening target in Asia/Kolkata.
- The scheduled instructions were strengthened into a cautious build-and-verify loop: inspect live repository state, complete one meaningful task, run available checks, update this log, and report only verified outcomes.
- The task should avoid cosmetic daily commits. If execution is blocked, document the exact blocker and prepare the next safe action instead.
- Notifications should focus on meaningful milestones, blockers requiring the user's decision, and safety/security issues rather than routine noise.
- This automation does not guarantee continuous background execution, unlimited ChatGPT usage, local machine access, or deployment. Scheduled runs can be limited by plan quotas, tool availability and execution constraints.
- GitHub Actions may provide repeatable cloud builds/tests for a public repository, but a workflow must be added and its run results inspected before claiming success. GitHub Pages hosts static websites; it does not host blockchain validators.
- User involvement should be minimized, not eliminated: approval is still required for paid resources, account creation, public testnet/mainnet launch, handling real funds, legal decisions and other consequential actions.

## Definition of done for the first meaningful milestone

- A pinned, compatible Cosmos SDK / CometBFT / Go version set is documented with official references.
- The repository contains an actual Go chain application (not just docs or pseudocode).
- Automated build/test workflow is present.
- The application compiles successfully in a reproducible environment.
- A local development chain can start and process a signed IND transfer.
- The sender balance, receiver balance, fee deduction and fee distribution are verified by tests.

## Session log

### 2026-12-18 — Project execution plan created
- Work completed: created this durable build-control file and defined the staged development process.
- Code changes: none; no blockchain application has been scaffolded yet.
- Tests: none.
- Blockers: exact compatible SDK / CometBFT / Go versions and available free build environment must be verified before scaffolding.
- Next task: verify current official compatibility and select a pinned toolchain; then scaffold the smallest real Cosmos SDK chain application.

### 2026-12-18 — Toolchain compatibility research

- Work completed: checked the current Cosmos SDK supported-version table, Cosmos SDK v0.55.2 release notes and module manifest, CometBFT v0.40.1 release notes and module manifest, and the official Go release history.
- Files added: `docs/TOOLCHAIN.md`.
- Proposed first-build pins: Cosmos SDK v0.55.2, CometBFT v0.40.1, Go 1.26.12.
- Rationale: SDK v0.55.2 declares Go 1.26.11 and CometBFT v0.40.0 in its module manifest; its release notes explicitly recommend CometBFT v0.40.1. The official supported-version table lists SDK 0.55.x and CometBFT 0.40.x. Go 1.26.12 is the current 1.26 patch release and satisfies the SDK's Go directive.
- Commit: `412f9820b1d1f50b605d0ea6430d90aa26920f6b` (toolchain research document).
- Tests/evidence: official release metadata and source manifests inspected; no INDcoin code exists yet, so no Go build or tests were run.
- Status: toolchain candidate **PROPOSED — NOT YET BUILD-VERIFIED**. The SDK manifest/release-note CometBFT patch difference is documented and must be resolved by the app's actual module graph and CI.
- Not verified: generated app compatibility, dependency resolution, compilation, tests, Ignite compatibility, local chain startup, transfers, fees or validator operation.
- Blockers: no official-template scaffold has been generated; no CI workflow exists yet.
- Next exact task: inspect the official Cosmos SDK v0.55.2 tutorial/example scaffold and create the smallest real application skeleton with pinned dependencies; then add GitHub Actions to compile and test it before marking any toolchain pin VERIFIED.


### 2026-12-19 — Independent toolchain compatibility cross-check

- Work completed: inspected the official `cosmos/evm` v0.8.0 release notes. That release explicitly pairs Cosmos SDK v0.55.2, CometBFT v0.40.1 and minimum Go 1.26.12, corroborating the proposed version combination in a real upstream Cosmos application.
- Files changed: `docs/TOOLCHAIN.md` (added dated cross-project evidence and clarified its limits); `docs/BUILD_STATUS.md` (this entry).
- Commit: toolchain evidence commit 0e40dbadde09c8f640f5fbbce9246bf420b63d82; progress-log commit to follow.
- Checks/evidence: official release page inspected at https://github.com/cosmos/evm/releases/tag/v0.8.0. The release notes also record a dependency bump to SDK v0.55.2 and CometBFT v0.40.1.
- Test commands/results: none. No INDcoin Go module or application exists, so no `go mod graph`, `go mod verify`, `go test ./...` or `go build ./...` was run.
- Status: proposed version set has stronger upstream compatibility evidence, but remains **IN PROGRESS — NOT BUILD-VERIFIED** for INDcoin.
- Not verified: exact INDcoin dependency graph, application scaffold, compilation, tests, local node startup, account prefix/denom configuration, transfers, fee distribution or validator operation.
- Blocker: the available GitHub connector can read/write repository files but cannot generate and execute a full Go scaffold in a local shell. A safe next unit is to add an official-template-derived application and a CI workflow only after the exact v0.55.2 app structure and dependencies are established; do not use Cosmos EVM as a template by copying its large app wholesale.
- Next exact task: inspect the tagged Cosmos SDK v0.55.2 app wiring and official app-construction tutorial, identify the smallest supported app layout and its module/dependency requirements, then create a minimal INDcoin application plus CI that proves dependency resolution, build and tests.


### 2026-12-20 — Version-matched application structure reviewed

- Work completed: inspected the official Cosmos SDK v0.55.2 Git tree and the tagged SimApp application wiring, genesis, daemon command, module manifest and usage notes. Confirmed SimApp is a separate testing/educational module, not a ready-to-copy small INDcoin starter.
- Files added: `docs/SCAFFOLD_DECISION.md`, recording the safe implementation approach, initial file layout, chain identity requirements and build gates.
- Commit: scaffold decision document `774d4b8550d4c94442c681e249bd581cc3600377`.
- Evidence: official tagged sources linked in `docs/SCAFFOLD_DECISION.md`; the v0.55.2 SimApp manifest declares Go 1.26.11 and CometBFT v0.40.0, while the SDK release notes recommend v0.40.1 for chains.
- Tests/commands: none. No Go source was generated, and no `gofmt`, `go mod verify`, `go test ./...` or `go build ./...` was run.
- Status: application scaffold **NOT STARTED**; toolchain **IN PROGRESS — not build-verified**; scaffold approach **VERIFIED as a documented design decision only**, not as executable code.
- Not verified: exact minimal dependency graph, keeper wiring compilation, chain prefix/denom behavior, CI execution, local node startup, transfers, fee distribution or validators.
- Blocker: this run can inspect and commit repository text through the GitHub connector, but has no repository-local Go shell to generate/format/compile the app. Creating an untested handwritten SDK app would risk committing an invalid skeleton.
- Next exact task: establish a reproducible Go execution path for this repository (prefer a GitHub Actions workflow once the minimal source/module exists, or use a supported Go-capable GitHub workspace); then implement the smallest root Go module and daemon against the tagged v0.55.2 APIs and let CI resolve the CometBFT patch version.


### 2026-12-21 — Ignite v30 scaffold path identified

- Work completed: checked official Ignite CLI compatibility documentation, v30.0.0 release notes and command migration guide. Confirmed Ignite v30.x.y targets Cosmos SDK v0.55.x; its v30.0.0 scaffold baseline is SDK v0.55.0 / CometBFT v0.40.0 and Cosmos commands use the `ignite cosmos` namespace.
- Files changed: `docs/SCAFFOLD_DECISION.md`, `docs/TOOLCHAIN.md`, and this progress log.
- Commits: scaffold decision `59d37391e1c9e1b0d9abd1bd9c5ab670f8d85867`; toolchain assessment `641c6f6883b0256d56aa8b27c2138881d5950176`; progress-log commit pending.
- Checks/evidence: official compatibility table and release/migration documentation inspected: https://github.com/ignite/cli ; https://github.com/ignite/cli/releases/tag/v30.0.0 ; https://docs.ignite.com/migration/v30.0.0 .
- Test commands/results: none. Ignite was not executed; no Go source or module exists; no formatting, dependency resolution, compilation or tests were run.
- Status: scaffold generator direction **VERIFIED as upstream compatibility evidence only**; exact Ignite patch pin **NOT STARTED**; application scaffold **NOT STARTED**; build/CI **NOT STARTED**; toolchain remains **IN PROGRESS — not build-verified**.
- Important caveat: Ignite v30's template starts from SDK v0.55.0, so the generated code must be reviewed and upgraded to SDK v0.55.2 before being accepted. Family compatibility does not prove this exact chain builds.
- Blocker: the current GitHub connector can edit repository text but does not provide a shell in which to execute Ignite/Go, inspect generated files locally, or run tests. No Actions workflow exists yet. Do not commit guessed generated source.
- Next exact task: identify the exact latest stable Ignite v30 patch release and its installation/checksum instructions from official release assets; then use a disposable GitHub Actions job or another available Go-capable runner to generate the chain in a temporary directory, inspect the output, upgrade SDK to v0.55.2, and only then commit reviewed source plus CI.


### 2026-12-22 — Ignite stable-release availability rechecked and corrected

- Work completed: rechecked the official Ignite CLI release listing and GitHub Releases API before selecting a generator. The lookup for release tag `v30.0.0` returned HTTP 404. The latest numbered v30 release visible in the official release listing is `v30.0.0-rc.2`; the project also publishes a moving `nightly` prerelease. The upstream v30.x.y to Cosmos SDK v0.55.x compatibility-family statement remains valid, but the previously assumed stable `v30.0.0` binary is not published in the checked release API.
- Files changed: `docs/TOOLCHAIN.md` and `docs/SCAFFOLD_DECISION.md` now explicitly correct the release assumption and block selection of an RC/nightly generator as the pinned INDcoin baseline.
- Commits: toolchain correction `fa194d7d71d5ce1b2a375a87bb8dc58c40b699f3`; scaffold correction `9e357f4775e0c87c1871f7a862c5477ecf7a191d`; progress-log update `88f36c707d3281fa411ddb859527cf4b6b1f3819`.
- Evidence checked: https://github.com/ignite/cli/releases ; https://api.github.com/repos/ignite/cli/releases/tags/v30.0.0 (404) ; https://api.github.com/repos/ignite/cli/releases/tags/v30.0.0-rc.2 ; https://github.com/ignite/cli (compatibility table).
- Test commands/results: no Ignite command, Go command or build was run. No app source exists and no GitHub Actions workflow exists. GitHub file reads/writes succeeded; changed documentation was fetched again after commit.
- Status: Ignite v30 family compatibility **VERIFIED as upstream documentation evidence only**; stable Ignite v30 patch pin **BLOCKED**; executable scaffold **NOT STARTED**; Go compilation/tests **NOT RUN**; local chain/transactions/fee policy **NOT STARTED**; public testnet/mainnet **NOT STARTED**.
- What was not verified: no binary checksum was selected or validated, no generator was installed/executed, no template output was inspected, and no dependency graph or build was tested.
- Blocker: the official release lookup does not expose a stable v30.0.0 release; only an RC and moving nightly are visible. The available GitHub connector supports repository file edits and read-only Actions inspection, but this run did not expose a workflow-dispatch action or a Go shell. Do not use an unverified release candidate or fabricate an app skeleton.
- Next exact task: inspect the official Cosmos SDK v0.55.2 tagged source for a minimal non-SimApp app constructor/daemon example and its complete module requirements; prepare a CI-first scaffold using a pinned Go toolchain and only verified module versions. If the exact app wiring cannot be sourced safely, keep the scaffold blocked rather than committing guessed code.


### 2026-12-23 — Official scaffold-source and Ignite tag verification

- Work completed: rechecked the official Cosmos SDK v0.55.2 source tree and app-wiring documentation. The concrete SDK application example remains SimApp; it is a broad educational/testing app, not a minimal starter. The official app-anatomy and app-wiring material explains runtime/depinject wiring and points to SimApp rather than supplying a separate complete minimal v0.55.2 chain template.
- Ignite release distinction clarified: official v30 migration documentation and the repository changelog describe v30.0.0, but direct GitHub Releases API lookup and Git tag-ref lookup for `v30.0.0` both returned 404 on 2026-12-23. The exact `v30.0.0-rc.2` release and source tag do exist. Therefore v30.0.0 documentation/changelog references are not proof of a published stable binary/tag. The RC is suitable only for a disposable template experiment, not as the accepted INDcoin toolchain pin.
- Files changed: `docs/SCAFFOLD_DECISION.md` (documented the source findings and a gated disposable CI probe); `docs/TOOLCHAIN.md` (refreshed compatibility and release-status evidence); `docs/BUILD_STATUS.md` (this entry).
- Commits: scaffold decision `e52bba203de3fb820ea2f0da1c689932f2a8490c`; toolchain assessment `0bd9bf1c1dc8ee09c4d69b83241ba719a0008c9a`; progress-log commit is this update.
- Checks/evidence: official SDK v0.55.2 tagged tree; official SDK app-anatomy/app-wiring documentation; official Ignite v30 migration guide and changelog; GitHub API release/tag lookups. The INDcoin Actions API currently reports zero workflow runs.
- Test commands/results: no Go, Ignite, formatting, dependency-resolution or test command was executed. No application code exists. GitHub file updates succeeded; the two changed decision documents were committed, but post-commit fetch verification is recorded separately below.
- Status: candidate SDK/CometBFT/Go set **IN PROGRESS — not INDcoin-build-verified**; stable Ignite v30.0.0 release/tag **BLOCKED**; Ignite v30.0.0-rc.2 **AVAILABLE FOR DISPOSABLE EVALUATION ONLY**; application scaffold **NOT STARTED**; CI **NOT STARTED**; local transfers and fee distribution **NOT STARTED**; public testnet/mainnet **NOT STARTED**.
- Not verified: RC source build, Ignite installation, generated template, generated module graph, SDK v0.55.2 upgrade, CometBFT v0.40.1 resolution, gofmt, go mod verify, go test, go build, local node startup, chain ID/denom/prefix runtime behavior, transfers, fee allocation, validators or network deployment.
- Blocker: this run has GitHub file read/write and Actions read access, but no repository-local Go shell and no workflow-dispatch action. There are no existing Actions workflows/runs to use as an execution environment yet. Do not commit guessed SDK wiring.
- Next exact task: add a narrowly scoped, non-deploying GitHub Actions scaffold-probe workflow on a separate branch or via manual dispatch, using the immutable Ignite v30.0.0-rc.2 source tag only in a disposable workspace; verify the official source-build procedure, generate a temporary app, and capture its source/dependency evidence without automatically pushing generated code. If source build or scaffold is not reproducible, abandon the RC route and continue with SDK v0.55.2 API wiring.


### 2026-12-24 — First pinned Go / Cosmos SDK / CometBFT CI dependency probe added

- Work completed: added a non-deploying GitHub Actions workflow that runs on pushes to main affecting the probe or toolchain/progress documents, and supports manual dispatch. It installs Go 1.26.12, creates a temporary Go module outside the repository, pins Cosmos SDK v0.55.2 and CometBFT v0.40.1, imports representative SDK/CometBFT packages, then runs go mod tidy, go mod verify, records the resolved module versions, and runs go test ./... and go build ./.... The temporary module is removed at job exit; no generated app or dependency files are committed.
- Files changed: .github/workflows/sdk-dependency-probe.yml and this progress log.
- Workflow commit: 2e708e837e822350eede84c023b2e427a8c0892a.
- Current workflow run: [run #1](https://github.com/rishavg445-beep/indcoin/actions/runs/51597000381), triggered by the workflow commit. First API read showed queued; the subsequent read showed in_progress. No conclusion or test result is available yet.
- Fresh official evidence checked 2026-12-24: Go's official downloads page lists Go 1.26.12 and its Linux AMD64 SHA-256; Go release history dates 1.26.12 to 2026-12-08. Cosmos SDK v0.55.2 release notes state that SDK v0.55.2 uses CometBFT v0.40.0 and advise chains to bump to v0.40.1. Cosmos EVM v0.8.0 release notes independently list SDK v0.55.2, CometBFT v0.40.1 and minimum Go 1.26.12. Ignite's current official release page still shows v30.0.0-rc.2 as the latest numbered v30 release, with a moving nightly also listed; the RC template baseline remains v0.55.0 / CometBFT v0.40.0.
- Official sources: https://go.dev/dl/ ; https://go.dev/doc/devel/release ; https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2 ; https://github.com/cosmos/evm/releases/tag/v0.8.0 ; https://github.com/ignite/cli/releases .
- Checks performed in this session: repository documents and current default-branch files inspected; latest commits inspected; workflow file fetched after commit; Actions API confirms the run was created and started. No local Go command was available in this session.
- Status: Go 1.26.12 release VERIFIED as an official Go release; SDK/CometBFT pair IN PROGRESS — upstream evidence supports the candidate pair, INDcoin dependency probe pending; CI workflow CREATED — run IN PROGRESS; actual INDcoin app NOT STARTED; local chain, transfers, 90/10 fee behavior, validators, wallet, explorer and public network NOT STARTED.
- Not verified: the Actions job has not yet returned a conclusion; module resolution, package compilation, tests and build are pending. This probe is only a dependency/API compilation check, not a Cosmos SDK application build and not a chain runtime test.
- Blockers: no Go application exists yet. The Ignite stable-release/tag issue remains unresolved; the RC is not accepted as the project's pinned generator.
- Next exact task: inspect Actions run 51597000381 and its job logs/steps. If it passes, proceed with a separate disposable Ignite v30.0.0-rc.2 template experiment, recording the RC caveat and reviewing generated source before any app code is committed. If it fails, diagnose and correct the probe before scaffolding.


### 2026-12-24 — Dependency probe passed; CI trigger scope tightened

- Verified Actions run 51597000381 completed with conclusion SUCCESS: https://github.com/rishavg445-beep/indcoin/actions/runs/51597000381 .
- Verified job steps all succeeded: checkout, setup-go, toolchain record, dependency resolution, module verification, go test and go build.
- Exact log evidence: Go 1.26.12 linux/amd64 was installed; go mod verify printed "all modules verified"; go list -m resolved github.com/cosmos/cosmos-sdk v0.55.2 and github.com/cometbft/cometbft v0.40.1; go test ./... completed with the temporary probe package reporting no test files; go build ./... completed successfully. The workflow job conclusion is SUCCESS.
- A second identical run (51597121019), caused by the initial progress-log path filter, also completed SUCCESS. To prevent progress-log-only commits from triggering repeated dependency probes, workflow commit 3f75700d6811a27d5f90d7fdf43ffc0be4b9a84d removed docs/BUILD_STATUS.md from the push path filter. The workflow now runs for its own changes and TOOLCHAIN.md changes, plus manual dispatch. Its updated workflow file was fetched and verified.
- Files changed during this unit: .github/workflows/sdk-dependency-probe.yml; docs/BUILD_STATUS.md.
- Commits: workflow creation 2e708e837e822350eede84c023b2e427a8c0892a; trigger-scope correction 3f75700d6811a27d5f90d7fdf43ffc0be4b9a84d; this progress-log update is committed separately.
- What this proves: the selected Go version can resolve, verify and compile representative packages from the exact Cosmos SDK v0.55.2 and CometBFT v0.40.1 module pair in a clean temporary module.
- What this does not prove: no INDcoin application source exists; no application wiring, daemon binary, genesis configuration, ind address prefix, uind denomination, local node, signed transfer, fee distribution, staking, validator or network behavior was built or tested. The probe has no application-specific unit tests.
- Status: candidate Go/SDK/CometBFT dependency set **VERIFIED FOR THE PROBE ONLY**; reusable dependency CI **VERIFIED**; INDcoin application scaffold **NOT STARTED**; local chain/transactions/90-10 fee policy/validators **NOT STARTED**; wallet/explorer/public testnet/mainnet **NOT STARTED**.
- Next exact task: use the now-proven Go runner to execute the Ignite v30.0.0-rc.2 generator in a disposable workspace, record its exact generated module versions and source tree, then test whether the generated app can be upgraded to SDK v0.55.2 / CometBFT v0.40.1. Keep all RC output temporary until reviewed and built; do not commit it automatically.


### 2026-12-25 — Disposable Ignite scaffold CI experiment added

- Work completed: added a non-deploying GitHub Actions workflow that checks out the exact official Ignite `v30.0.0-rc.2` source tag, builds it from source using the documented `make install` route, generates a temporary minimal Cosmos SDK chain with the IND prefix and uind default denomination, upgrades the temporary module to Cosmos SDK v0.55.2 / CometBFT v0.40.1, and runs formatting, module verification, tests and compilation. Generated source is not committed to the repository; the workflow attempts to retain it as a short-lived Actions artifact for review.
- Files changed: `.github/workflows/ignite-scaffold-probe.yml`.
- Workflow commit: `685a7d3cb2726fe69277a122b92613a0cfd67a2a`.
- Official sources checked 2026-12-25: Ignite v30.0.0-rc.2 release notes identify its template baseline as SDK v0.55.0 / CometBFT v0.40.0; official Ignite install docs describe building from source with `make install`; current v30 CLI docs document `ignite cosmos scaffold chain`, `--path`, `--address-prefix`, `--default-denom`, `--minimal`, and `--skip-git`. Sources: https://github.com/ignite/cli/releases/tag/v30.0.0-rc.2 ; https://docs.ignite.com/guide/install/ ; https://docs.ignite.com/nightly/cli-commands/cli-commands .
- Checks/evidence: workflow file fetched from GitHub after commit and its contents inspected. GitHub Actions run #1 was created on 2026-12-25 (run ID `51794427497`) and was QUEUED at the time of this update: https://github.com/rishavg445-beep/indcoin/actions/runs/51794427497 .
- Test commands/results: no local commands were run in this session. The workflow's generator build, scaffold command, dependency upgrade, `go mod tidy`, `go mod verify`, `gofmt`, `go test ./...` and `go build ./...` have NOT YET been observed to complete; run conclusion is pending.
- Status: dependency-only SDK/CometBFT probe **VERIFIED FOR THAT TEMPORARY PROBE ONLY**; disposable Ignite scaffold workflow **CREATED — RUN QUEUED**; Ignite RC **EXPERIMENTAL ONLY, NOT ACCEPTED AS A STABLE PROJECT PIN**; actual INDcoin application **NOT STARTED**; local chain, transfers, fee distribution, validators, wallet, explorer and public testnet **NOT STARTED**.
- Not verified: successful Ignite source build, generated source layout, generated dependency versions, upgrade to SDK v0.55.2 / CometBFT v0.40.1, formatting, module integrity, application tests, application compilation, chain ID runtime configuration, local node startup, signed transfers, 90/10 fee allocation or validator behavior. Artifact availability is also pending the workflow result.
- Blockers/risks: Ignite v30.0.0-rc.2 is a release candidate. The template may need compatibility fixes when upgraded from its v0.55.0 baseline. The job is isolated in a disposable runner and has read-only repository permissions; no generated source is pushed and no network is deployed.
- Next exact task: inspect Actions run `51794427497`, its job steps and logs. If successful, download/review the short-lived generated-source artifact and determine the minimal reviewed source set to bring into INDcoin. If it fails, fix only the evidenced failure or abandon the RC route; do not mark the application or toolchain verified from a template probe alone.


### 2026-12-26 — Ignite disposable scaffold probe failure diagnosed

- Work completed: inspected the live default-branch repository, all five required project documents, the current workflow, latest tree, the failed Actions run and its full job logs. Also rechecked current official Ignite release information and Cosmos SDK release notes.
- Important correction to the prior report: the Ignite scaffold workflow did **not** reach the scaffold-generation step. The run completed with conclusion **FAILURE**. Ignite source itself compiled/installed successfully from the exact v30.0.0-rc.2 source commit `618be91cb14729c800f14e6e295605220cdfea89`, but the next step failed while resolving the CLI's module graph before the `ignite cosmos scaffold chain` command ran.
- Exact failure: dependency resolution attempted to find `github.com/quic-go/quic-go/integrationtests/tools/proxy` through the test imports of `github.com/libp2p/go-libp2p/p2p/transport/quic`; Go selected quic-go v0.67.0, which does not contain that package. The job exited with code 1. The subsequent dependency-upgrade, gofmt, test and build steps were skipped. No generated application directory or artifact was produced.
- Actions evidence: run [51794427497](https://github.com/rishavg445-beep/indcoin/actions/runs/51794427497), job ID `160123039179`. Job steps confirm Ignite source build succeeded and the scaffold step failed. Artifact listing is empty.
- Independent dependency probe remains valid: run [51597000381](https://github.com/rishavg445-beep/indcoin/actions/runs/51597000381) completed with SUCCESS for the isolated SDK/CometBFT package-resolution probe only. This does not imply an app build.
- Files changed this session: `docs/BUILD_STATUS.md` only.
- Commit: pending this log update.
- Checks/evidence: fetched the five required documents from the default branch; inspected the live recursive Git tree and current workflow YAML; inspected Actions run metadata, job steps and decoded logs; confirmed no artifact was uploaded. No repository code, workflow or generated application was changed in this session.
- Current status:
  - Go 1.26.12 + Cosmos SDK v0.55.2 + CometBFT v0.40.1 dependency-only probe: **VERIFIED FOR THE PROBE ONLY**.
  - Ignite v30.0.0-rc.2 source compilation/install: **VERIFIED IN THE TEMPORARY RUNNER**.
  - Ignite scaffold generation: **BLOCKED — command was never reached**.
  - Generated INDcoin application: **NOT STARTED**.
  - INDcoin application compile/tests/local chain/transfers/fee distribution/validators: **NOT STARTED**.
  - Public testnet/mainnet: **NOT STARTED**.
- What was not verified: generated app source, generated dependency versions, upgrade to SDK v0.55.2 / CometBFT v0.40.1, gofmt, go mod verify for the generated app, app tests/build, runtime chain IDs, prefix/denom behavior, signed transfers, staking or fee split.
- Blocker: Ignite's source build succeeded, but its own Go dependency resolution failed in the scaffold workflow due to a missing quic-go test-only package at the version selected by Go. There is no artifact to inspect. Do not report the prior progress message's “3/8 setup steps” as scaffold progress; the actual scaffold command failed before running.
- Next exact task: inspect Ignite v30.0.0-rc.2's pinned `go.mod` and libp2p/quic dependency versions, identify the narrowest upstream-compatible pin or build flag that avoids the missing test-only import, and rerun the disposable probe. Do not add speculative `replace` directives or unverified dependency pins to INDcoin. If the conflict is intrinsic to the RC's source build, abandon the RC generator and derive the app from version-matched Cosmos SDK v0.55.2 source instead.

### 2026-12-27 — Preserve partial Ignite scaffold output for diagnosis

- Work completed: re-inspected the five required project documents, live default-branch tree, latest commits, the Ignite probe workflow, and the full failed Actions job log. Rechecked current official Cosmos SDK v0.55.2 release/upgrade guidance, Ignite v30 RC release notes, and current Cosmos SDK application documentation.
- New detail from the full log: the failure is not isolated to a single QUIC package. During the scaffold command's dependency resolution, Go also reports that github.com/nunnatsa/ginkgolinter@v0.25.0 does not contain github.com/nunnatsa/ginkgolinter/types, alongside the missing github.com/quic-go/quic-go/integrationtests/tools/proxy package selected from quic-go v0.67.0. The failing step did not leave an artifact, because the shell exited immediately on the Ignite command before copying the partially generated directory.
- Safe workflow correction: changed the disposable scaffold step to capture the Ignite command's exit status, copy any files produced (including a partial go.mod) to the artifact directory, record whether a go.mod exists, and then return the original failure code. The job remains non-deploying and read-only; no generated code is pushed to the repository. The artifact upload step still runs with if: always().
- Files changed: .github/workflows/ignite-scaffold-probe.yml.
- Commit: 9bb8da8132d3a04a4788a40b704e6ef73860a0b3.
- Post-commit check: fetched the workflow again from the default branch; current blob SHA 24b031a3d1892911611ebc17944c1861cf740bfc; verified the diagnostic-copy logic is present.
- CI status: the new push-triggered run has been requested by the workflow-file commit; its run ID and result must be read before any success claim. No new scaffold/build/test result is claimed in this log entry.
- Existing evidence remains limited: Actions run 51597000381 verified the isolated SDK v0.55.2 / CometBFT v0.40.1 dependency probe. Actions run 51794427497 verified the Ignite RC source build/install but failed during scaffold command dependency resolution. Neither run compiled an INDcoin app.
- Official sources checked 2026-12-27:
  - Cosmos SDK v0.55.2 release notes: https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2 (the SDK release states its module uses CometBFT v0.40.0 and advises chains to bump to v0.40.1).
  - Cosmos SDK v0.55 upgrade reference: https://github.com/cosmos/cosmos-sdk/blob/main/UPGRADING.md (describes breaking changes and app-side wiring requirements).
  - Ignite v30.0.0-rc.2 release notes: https://github.com/ignite/cli/releases/tag/v30.0.0-rc.2 (release candidate template baseline is SDK v0.55.0 / CometBFT v0.40.0).
  - Cosmos SDK v0.55 documentation/tutorial overview: https://docs.cosmos.network/sdk/latest/tutorials/example/00-overview (describes the official quickstart and incremental module/app wiring path).
- Tests/commands: no local Go or Ignite command was executed in this session. The prior Actions run's make install passed; its scaffold command failed. This session changed only the failure-capture behavior; the new workflow result is pending.
- Current milestone statuses:
  - Go 1.26.12 + SDK v0.55.2 + CometBFT v0.40.1: VERIFIED FOR THE ISOLATED DEPENDENCY PROBE ONLY.
  - Ignite v30.0.0-rc.2 source build/install: VERIFIED IN THE PRIOR TEMPORARY RUNNER.
  - Ignite scaffold command: BLOCKED — dependency resolution failure; partial output capture now improved.
  - Generated INDcoin app: NOT STARTED.
  - App compilation/tests, local node, chain ID/prefix/denom runtime checks, signed transfers, 90/10 fee behavior, staking and validators: NOT STARTED.
  - Public testnet/mainnet: NOT STARTED.
- Not verified: whether the failing scaffold run produced useful partial source, whether the new artifact will upload, the exact upstream cause/fix for both missing test imports, SDK upgrade, generated app formatting/tests/build, local chain runtime or any economic behavior.
- Next exact task: inspect the new Actions run and download its diagnostic artifact if present. Read the generated go.mod and source to identify whether Ignite completed file generation before its post-generation tidy failed. Then test any dependency workaround only inside the disposable workflow; do not add a replace or version override to INDcoin without proving it against the exact upstream source and CI. If the RC remains brittle, switch to the versioned Cosmos SDK v0.55.2 tutorial/application source path rather than pinning a moving or unsupported Ignite dependency set.


### 2026-12-28 — Disposable scaffold artifact inspected; CI experiment narrowed

- Work completed: inspected all five required project documents from the default branch, the latest commits, the full Actions job log for run 52121546176, and downloaded/examined its diagnostic artifact (artifact ID 17980673511; SHA-256 `304865af8f9a628e13c91f1efd566d7d2efc5bc31c605825cf00b4a723307b22`). The artifact contains 55 generated files, including a real Cosmos SDK app constructor, daemon command, module wiring, tests, Makefile, proto configuration and go.mod. This proves Ignite generated a substantial disposable source tree before its post-generation dependency tidy failed; it does not prove the tree builds.
- Exact failure confirmed from logs: `go mod tidy` attempts to resolve packages referenced by the optional generated Go `tool (...)` block. It fails because golangci-lint's ginkgolinter imports the absent `github.com/nunnatsa/ginkgolinter/types`, and a transitive libp2p QUIC test import requests the absent `github.com/quic-go/quic-go/integrationtests/tools/proxy` package from quic-go v0.67.0. The generated app go.mod initially pins Cosmos SDK v0.55.0 and CometBFT v0.40.0; its app config sets account prefix `ind` and default bond denom `uind`. Its generated config.yml still contains placeholder `token` allocations, and it does not yet establish the agreed local chain ID. These are known template defaults, not accepted INDcoin configuration.
- Safe CI experiment changed: updated `.github/workflows/ignite-scaffold-probe.yml` so the disposable job continues when Ignite exits nonzero only if a generated go.mod exists; in the temporary artifact only, it removes the optional `tool (...)` block (with an exact-one-block guard), edits direct requirements to Cosmos SDK v0.55.2 and CometBFT v0.40.1, downloads/verifies dependencies, then runs gofmt, `go test ./...` and `go build ./...`. This is an experiment, not a production dependency override or accepted source change.
- Files changed: `.github/workflows/ignite-scaffold-probe.yml`.
- Workflow commit: `e55ed24b4e5f297b76d182ccdb2f408fd715f35d`; workflow blob SHA after write: `cf49e67aef2fd30fbf55f5e77caecb42c4cb6e72`.
- Progress log update: this entry. The log was fetched immediately before editing; current blob SHA used: `3f6add5a75eeda2654d1a69589e9d8194335d23c`.
- Tests/evidence: artifact ZIP integrity and file listing inspected locally; go.mod, config.yml and app prefix/denom source inspected. Local Go is v1.23.2, below the required Go 1.26.12, so no local app compilation was attempted. The previous Actions run 52121546176 is confirmed `failure` at the Ignite scaffold command, with the artifact upload step successful. No test/build success is claimed for the generated app.
- Current milestone statuses:
  - Go 1.26.12 + SDK v0.55.2 + CometBFT v0.40.1: VERIFIED FOR THE ISOLATED DEPENDENCY PROBE ONLY.
  - Ignite RC source build/install: VERIFIED.
  - Disposable scaffold source generation: VERIFIED TO HAVE PRODUCED 55 FILES; post-generation tidy failed.
  - Generated app dependency upgrade/build/tests: IN PROGRESS — new isolated CI experiment pending.
  - Production INDcoin Go app in repository: NOT STARTED.
  - Local chain ID, genesis denomination cleanup, signed transfers, 90/10 fee behavior, staking and validators: NOT STARTED.
  - Public testnet/mainnet: NOT STARTED.
- Not verified: whether removing the optional tool block is sufficient to resolve all package graph issues; whether the SDK v0.55.2 / CometBFT v0.40.1 generated app compiles or tests; whether the app can initialize/start; whether generated module names, chain IDs and genesis are correct for INDcoin; or any economic/security behavior.
- Official references checked 2026-12-28:
  - Cosmos SDK v0.55.2 release: https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2 (SDK's own module baseline uses CometBFT v0.40.0; chains should bump to v0.40.1).
  - Cosmos SDK v0.55 upgrade reference: https://github.com/cosmos/cosmos-sdk/blob/main/UPGRADING.md (breaking application wiring changes).
  - Ignite v30.0.0-rc.2 release: https://github.com/ignite/cli/releases/tag/v30.0.0-rc.2 (template baseline SDK v0.55.0 / CometBFT v0.40.0).
  - Cosmos SDK app architecture and CometBFT responsibilities: https://github.com/cosmos/cosmos-sdk-docs/blob/main/docs/learn/intro/02-sdk-app-architecture.md .
- Next exact task: inspect the Actions run triggered by workflow commit `e55ed24b4e5f297b76d182ccdb2f408fd715f35d`. If dependency download, tests and build pass, fetch and inspect the new artifact and validate/adjust INDcoin chain ID, denomination-only genesis and module metadata before importing reviewed source. If it still fails, use the exact new failure to decide whether to remove/adjust only a disposable tool dependency or switch to the official SDK v0.55.2 app wiring; do not commit the RC-generated app until a clean build and tests pass.


### 2026-12-29 — Diagnose generated-app module metadata failure and correct probe

- Work completed: inspected the current default-branch README, chain specification, roadmap, security policy, build log, toolchain/scaffold decisions, latest commits, current probe workflow, and GitHub Actions run 52309646285 (job 161776707281). The run built/installed Ignite, generated the temporary application, removed the optional Go tool block, upgraded the temporary SDK/CometBFT requirements, and passed `go mod verify`; it then failed immediately before tests because Go reported that updates to go.mod were needed.
- Exact failure: the workflow used `go mod download all` after editing go.mod but did not run `go mod tidy` to reconcile the generated app's module graph. The failure was therefore a stale/incomplete module manifest at the test step, not evidence of a Go source compile error. The artifact (ID 18057365136; SHA-256 `e9329864873199260fd7c26fc2fb0ba8322580c2a8f2aa830806940de9635d66`) was successfully uploaded for later source inspection.
- Safe change: amended only the disposable CI workflow to run `go mod tidy` after removing the optional generator tool block and pinning Cosmos SDK v0.55.2 / CometBFT v0.40.1, followed by `go mod verify`. No generated source, dependency override, or chain code was committed.
- Files changed: `.github/workflows/ignite-scaffold-probe.yml`; `docs/BUILD_STATUS.md`.
- Workflow commit: be0ea2775344c46a0e7fabed44a7cae1427344af (blob SHA after write: 162c01c747d382751d705a0baab77311a8a90d7f).
- Tests/evidence: previous run 52309646285 conclusively shows Go 1.26.12 setup and Ignite source build/install succeeded; scaffold generated source; temporary direct pins were SDK v0.55.2 and CometBFT v0.40.1; `go mod verify` printed `all modules verified`; `gofmt` completed. `go test ./...` and `go build ./...` did not run because Go exited with “updates to go.mod needed”. The amended workflow has been committed but its new Actions result is not yet verified.
- Current milestone statuses:
  - Go 1.26.12 + SDK v0.55.2 + CometBFT v0.40.1 dependency-only probe: **VERIFIED FOR THE ISOLATED PROBE ONLY**.
  - Ignite v30.0.0-rc.2 source build/install: **VERIFIED IN CI**.
  - Disposable application source generation: **VERIFIED — source artifact produced**; not yet accepted into the repository.
  - Disposable module tidy, generated-app tests and compilation: **IN PROGRESS — corrected workflow run pending**.
  - Production INDcoin application, local chain startup, chain ID/genesis runtime behavior, signed transfers, 90/10 fee distribution, staking and validators: **NOT STARTED**.
  - Wallet, explorer, public testnet and mainnet: **NOT STARTED**.
- Not verified: the new `go mod tidy` step may reveal additional dependency or source problems; no generated-app `go test` or `go build` has passed; no chain runtime or economic behavior has been tested. The temporary template still needs chain-ID and genesis-allocation cleanup before any source import.
- Official information rechecked 2026-12-29: Cosmos SDK v0.55.2 release notes say the SDK uses CometBFT v0.40.0 and advise chains to bump to v0.40.1; the SDK upgrade reference describes v0.55 breaking changes; the official support-family table lists SDK 0.55.x and CometBFT 0.40.x as supported. Ignite's release page still lists v30.0.0-rc.2 as the numbered v30 release, and its notes describe the SDK v0.55.0 / CometBFT v0.40.0 template baseline. Sources: https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2 ; https://github.com/cosmos/cosmos-sdk/blob/main/UPGRADING.md ; https://docs.cosmos.network/sdk/latest/release-family ; https://github.com/ignite/cli/releases/tag/v30.0.0-rc.2 .
- Next exact task: inspect the new Actions run triggered by workflow commit be0ea2775344c46a0e7fabed44a7cae1427344af; if `go mod tidy`, `go mod verify`, `go test ./...` and `go build ./...` all pass, inspect the artifact's app module, genesis/config, app wiring and tests before preparing a separate reviewed source-import change. If it fails, use the exact failing command/log to make one further isolated correction. Do not claim an INDcoin app build or import the scaffold until all app checks pass.


### 2026-12-30 — Diagnose missing protobuf-generated Go types and add generation step

- Work completed: inspected the five required default-branch project documents and current workflow before changes. Inspected GitHub Actions run 52537938647 (job 162547942944) and its full job log. The Ignite scaffold command, temporary removal of the optional Go tool block, dependency pin update, `go mod tidy`, and `go mod verify` all completed; the log explicitly reports `all modules verified`.
- Exact application failure: `go test ./...` failed because generated custom-module Go types were absent, including undefined `GenesisState`, `Params`, `MsgUpdateParams`, and `_Msg_serviceDesc` in `x/indcoinprobe/types`. Inspection of the uploaded artifact (ID 18152825540; ZIP SHA-256 `1b743138a2a3d0561198291cc5a3c28fcf7180eed2edc729f72a037709dd3db4`) confirmed that proto source files existed but corresponding `.pb.go` files did not. Therefore the previous claim that module tidying was the only remaining failure was incomplete; the app had not yet run the Ignite protobuf generation step.
- Official command evidence checked 2026-12-30: Ignite's CLI documentation describes `ignite cosmos generate proto-go` as compiling protocol buffer files into the Go source required by Cosmos SDK. The same documentation family documents `--path` and `--yes`. Source: https://docs.ignite.com/nightly/cli-commands/cli-commands (current v30 namespace). This matches the command namespace used by the pinned Ignite v30 RC workflow.
- Safe change: inserted an explicit disposable-workflow step after scaffold generation and before dependency tidy: `ignite cosmos generate proto-go --path "$RUNNER_TEMP/indcoin-generated-app" --yes`. The step lists generated `.pb.go` files and fails closed if none are produced. Only the disposable experiment is changed; no generated application code or dependencies were imported into the main repository.
- Files changed: `.github/workflows/ignite-scaffold-probe.yml`.
- Workflow commit: `5c8c24316d9ee45952ced88035d64de3f5b95384`; new workflow blob SHA: `cd1478a95c2864f98c4216abf7a845f620223d33`.
- Progress-log file was fetched immediately before update; current blob SHA used: `00991bc67b095f030b62dc951f7434ca97ea4716`.
- Checks/evidence: re-fetched the workflow after commit and confirmed the protobuf generation step is present. GitHub Actions run lookup for the new commit had not yet returned a run at the time of this log update. No new test or application build result is claimed.
- Current milestone statuses:
  - Go 1.26.12 + Cosmos SDK v0.55.2 + CometBFT v0.40.1: **VERIFIED FOR THE ISOLATED DEPENDENCY PROBE ONLY**, not yet as a complete application toolchain.
  - Ignite v30.0.0-rc.2 source build/install: **VERIFIED IN CI**.
  - Disposable source generation: **VERIFIED**.
  - Disposable dependency tidy/verification: **VERIFIED IN RUN 52537938647**.
  - Protobuf Go generation: **IN PROGRESS — new CI step committed, execution not yet verified**.
  - Generated app tests/compilation: **BLOCKED pending protobuf generation; previous run failed before successful test completion**.
  - Production INDcoin app, local chain startup, chain-ID/genesis runtime behavior, signed transfers, 90/10 fee distribution, staking/validators, wallet, explorer and public testnet: **NOT STARTED**.
- Not verified: whether Ignite v30 RC proto generation succeeds in this generated app; whether generated Go files resolve the undefined types; whether tests/build then expose further source or SDK migration errors; whether app chain ID/genesis allocations are correct; and any runtime, transfer, fee, validator or security behavior.
- Next exact task: inspect the Actions run triggered by commit `5c8c24316d9ee45952ced88035d64de3f5b95384`; read the full job log. If proto generation succeeds, require `go mod tidy`, `go mod verify`, `gofmt`, `go test ./...` and `go build ./...` to pass before accepting the artifact. If generation fails, diagnose its exact Buf/protoc/toolchain error and make only a narrow disposable-workflow correction. Do not import the generated app until clean tests/build and chain identity/genesis review are complete.


### 2026-12-31 — Diagnose protobuf generation dependency ordering

- Work completed: re-read the default-branch README, chain specification, roadmap, security policy, progress log and current workflow before changing anything. Inspected GitHub Actions run 52769334454 and full job log (job 163329787205). Go setup, Ignite build, disposable app scaffold and artifact preservation passed; protobuf generation failed before any app tests/build.
- Exact failure: Ignite protobuf generation invoked go mod tidy and attempted to resolve packages imported by the generated optional Go tool block. The log shows missing github.com/nunnatsa/ginkgolinter/types and github.com/quic-go/quic-go/integrationtests/tools/proxy packages. The workflow removed that optional block only after protobuf generation, so cleanup was ordered too late.
- Safe change: moved removal of the generated optional tool block to immediately after scaffold creation and before protobuf generation. Kept SDK v0.55.2 / CometBFT v0.40.1 direct version pinning, go mod tidy, go mod verify, formatting, tests and build in a later step. This remains a disposable experiment; no generated application code was imported into the production repository.
- Files changed: .github/workflows/ignite-scaffold-probe.yml.
- Workflow commit: 78b274a5e73c8ceb85038b0d864eaad5debdce50.
- Checks/evidence: re-fetched workflow before edit and used its current blob SHA; GitHub update succeeded. Current run 52769334454 was inspected: protobuf generation failed; tests and application compilation were skipped. Its always() artifact upload succeeded (artifact ID 18248587079; 48,922 bytes). No test/build success is claimed.
- Milestone status:
  - Go 1.26.12 / SDK v0.55.2 / CometBFT v0.40.1: VERIFIED FOR ISOLATED DEPENDENCY PROBE ONLY.
  - Ignite v30.0.0-rc.2 source build and disposable app scaffold: VERIFIED IN CI.
  - Optional tool-block cleanup ordering: CORRECTED IN WORKFLOW; NOT YET EXECUTED.
  - Protobuf generation: BLOCKED pending corrected run.
  - Generated application tests/compilation: NOT VERIFIED.
  - Production INDcoin app, local chain, signed transfers, fee policy, validators, wallet, explorer and public testnet: NOT STARTED.
- Not verified: whether Ignite protobuf generation succeeds after optional tool removal; generated .pb.go output; application module resolution, go test ./..., go build ./..., runtime startup, genesis identity/allocation correctness, transfers, fees or validator behavior.
- Official information rechecked 2026-12-31: Cosmos SDK supported-family documentation lists SDK 0.55.x and CometBFT 0.40.x as supported; SDK v0.55.2 release notes say it uses CometBFT v0.40.0 and recommend v0.40.1; Ignite v30 documentation confirms the ignite cosmos generate proto-go command. Sources: https://cosmos-docs.mintlify.app/sdk/latest/release-family ; https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2 ; https://docs.ignite.com/nightly/cli-commands/cli-commands .
- Next exact task: inspect the Actions run triggered by workflow commit 78b274a5e73c8ceb85038b0d864eaad5debdce50. Confirm that the tool block is removed before ignite cosmos generate proto-go, then inspect its full logs. If proto generation succeeds, continue through go mod tidy, go mod verify, gofmt, go test ./... and go build ./...; otherwise diagnose the next exact error. Do not import generated code until all app checks pass and chain ID/genesis allocations are reviewed.


### 2027-01-01 — Confirm Ignite protobuf-generation failure persists after tool-block cleanup

- Work completed: re-read the five required default-branch project documents and inspected the current workflow, recent commits, and the Actions run triggered by workflow commit `78b274a5e73c8ceb85038b0d864eaad5debdce50`.
- Actual run: GitHub Actions run `52974948057` (run #6), job `164019778643`, completed with **failure**. Go setup, Ignite source build, disposable app generation, and the workflow's optional `tool (...)` block removal step all passed.
- Exact failure: `ignite cosmos generate proto-go` itself printed “Migrating tools...” and invoked `go mod tidy`. That operation again attempted to resolve optional tool packages `github.com/nunnatsa/ginkgolinter/types` and `github.com/quic-go/quic-go/integrationtests/tools/proxy`, plus tool command packages for golangci-lint, protoc-gen-go-grpc and Buf. The earlier cleanup step had passed, but the Ignite generation command re-entered tool migration and reproduced the same dependency failure. Protobuf output was not verified; app tests/build were skipped.
- Artifact: the always-run upload succeeded; artifact ID `18334401243`, 48,907 bytes, SHA-256 `5eb5bfdfe1b5a5d8b343c44c7708727f6aef2e3a6177989e833378d84f156082`. It is diagnostic generated source only, not a successful build.
- Decision: do not repeat the same Ignite command or add arbitrary quic-go / linter overrides. The Ignite RC disposable probe is now **BLOCKED** on its protobuf tool-migration path. Next work should inspect the artifact's Buf configuration and generator templates, then choose a separately pinned Buf/protoc generation path with exact upstream tool versions, or abandon the RC and return to the official SDK v0.55.2 application wiring. No generated source is accepted into the repository.
- Files changed in this session: `docs/BUILD_STATUS.md` only.
- Commit: pending immediately after this entry.
- Commands/tests: no local Go commands were available. CI evidence inspected: run `52974948057`; `go mod tidy` inside Ignite's protobuf generation failed; `go mod verify`, `gofmt`, `go test ./...` and `go build ./...` were not reached.
- Current milestone statuses:
  - SDK v0.55.2 / CometBFT v0.40.1 / Go 1.26.12: **VERIFIED FOR ISOLATED DEPENDENCY PROBE ONLY**; current upstream docs still list SDK 0.55.x and CometBFT 0.40.x as supported.
  - Ignite v30.0.0-rc.2 build and basic scaffold generation: **VERIFIED IN CI**.
  - Ignite RC protobuf generation: **BLOCKED** by tool migration dependency resolution.
  - Actual INDcoin application, application compilation, local node, signed transfers, fee distribution, validators, wallet, explorer and public testnet: **NOT STARTED**.
- Not verified: generated protobuf Go files, complete module graph, application tests/compilation, runtime chain ID/genesis behavior, transfers, fee split, validator operation, security or deployment.
- Official current information checked 2027-01-01: Cosmos SDK supported release families list 0.55.x and CometBFT 0.40.x; SDK v0.55.2 release notes recommend CometBFT v0.40.1; Go 1.26.12 release history confirms the patch release. Ignite v30 migration docs confirm Cosmos SDK commands moved under `ignite cosmos`; Ignite command docs list `ignite cosmos generate proto-go`. Sources: https://cosmos-docs.mintlify.app/sdk/latest/release-family ; https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2 ; https://go.dev/doc/devel/release ; https://docs.ignite.com/migration/v30.0.0 ; https://docs.ignite.com/nightly/cli-commands/cli-commands .
- Next exact task: download and inspect artifact `18334401243` (especially `go.mod`, Buf configuration and proto generation templates) to identify why Ignite re-adds tool dependencies. If the standalone Buf/protoc path can be pinned from official source and reproduced in CI without Ignite's migration hook, make a separate disposable workflow experiment; otherwise stop using the Ignite RC and prepare an SDK v0.55.2-based app scaffold from verified source. Do not import or claim a buildable application until protobuf generation, tests and compilation pass.


- Follow-up artifact inspection completed in this run: downloaded artifact `18334401243` and inspected its archive contents. The generated `go.mod` still contains a Go 1.26.5 module directive, SDK v0.55.0, CometBFT v0.40.0, and an unversioned `tool (...)` block including Buf, Cosmos protobuf plugins, grpc-gateway plugins, golangci-lint, goimports and protoc-gen-go. The workflow's pre-generation cleanup did remove the block in its step, but Ignite's “Migrating tools...” phase reintroduced/resolved the tool dependencies before Buf generation; the artifact was uploaded from the scaffold-generation step before that command's failed mutation, so it reflects the preserved pre-generation state. Buf templates invoke plugins through `go tool`, explaining why simply deleting the tool block is not a durable solution. No generated `.pb.go` files were found in the artifact. This confirms the next experiment must pin the Go tool module versions or bypass Ignite's migration layer with a separately pinned Buf toolchain; no version override has been guessed or committed.

### 2027-01-02 — Inspect recovered scaffold artifact and isolate protobuf toolchain boundary

- Work completed: re-read the required default-branch documents (this file, README.md, docs/CHAIN_SPEC.md, docs/ROADMAP.md and SECURITY.md), inspected the latest commits and current disposable Ignite workflow, and downloaded/inspected the diagnostic artifact from Actions run 52974948057 (artifact ID 18334401243).
- Artifact contents verified: 55 files, including a real generated Cosmos SDK application skeleton, app wiring, daemon commands, module keeper/tests, proto definitions, Buf configuration and Makefile. It is diagnostic output only and has not been imported into the repository.
- Exact protobuf configuration findings:
  - Root buf.yaml uses Buf configuration v2 and declares Cosmos/Google API dependencies.
  - proto/buf.gen.gogo.yaml invokes local plugins through `go tool`: `github.com/cosmos/gogoproto/protoc-gen-gocosmos` and `github.com/grpc-ecosystem/grpc-gateway/protoc-gen-grpc-gateway`.
  - The generated go.mod contains an unversioned `tool (...)` block for Buf, Cosmos protobuf plugins, grpc-gateway plugins, golangci-lint, goimports and protoc-gen-go-grpc. The artifact also shows the template baseline Go 1.26.5, Cosmos SDK v0.55.0 and CometBFT v0.40.0.
  - The workflow's call to Ignite protobuf generation is not an independent Buf invocation: the Ignite command enters tool migration, which reintroduces/resolves the generated tool block and triggers the same missing-package errors. Removing the block before calling Ignite therefore cannot isolate generation.
- Safe decision: do not add arbitrary quic-go/libp2p/linter overrides, and do not import the generated app. The next experiment must bypass Ignite's protobuf command after scaffold creation. It should build a separate, explicitly pinned protobuf-plugin tool environment and invoke Buf directly against the recovered proto configuration, or use Buf remote plugins pinned by immutable versions/digests if the required Cosmos plugin outputs can be reproduced. Plugin versions and generated output must be verified before modifying the main workflow.
- Files changed this session: docs/BUILD_STATUS.md only.
- Commit: to be recorded after this progress-log update.
- Checks/evidence: downloaded the actual GitHub Actions artifact; `unzip -l` confirmed its file inventory; inspected go.mod, buf.yaml, proto/buf.gen.gogo.yaml, proto/buf.gen.sta.yaml, proto/buf.gen.swagger.yaml and Makefile. The archive contains proto source but no generated `.pb.go` files. No Go/Buf/protoc command was run locally; no application tests or compilation were run.
- Current milestone statuses:
  - Go 1.26.12 + SDK v0.55.2 + CometBFT v0.40.1: **VERIFIED FOR THE ISOLATED DEPENDENCY PROBE ONLY**.
  - Ignite v30.0.0-rc.2 source build and basic disposable scaffold generation: **VERIFIED IN CI**.
  - Ignite RC protobuf-generation command: **BLOCKED** by its tool-migration dependency resolution.
  - Recovered application source: **INSPECTED, NOT ACCEPTED**; generated protobuf Go files absent.
  - Actual INDcoin application compilation/tests, local node, signed transfers, fee split, staking/validators, wallet, explorer and public testnet: **NOT STARTED**.
- Not verified: a standalone Buf/plugin toolchain, protobuf output, SDK v0.55.2 app compatibility, gofmt, app tests/build, genesis chain ID/denom runtime behavior, transfers, 90/10 fee accounting, validator operation or deployment.
- Current official compatibility evidence checked 2027-01-02: Cosmos SDK supported-family documentation lists SDK 0.55.x and CometBFT 0.40.x; Cosmos SDK v0.55.2 release notes say the SDK uses CometBFT v0.40.0 and recommend v0.40.1; Go's official release history records Go 1.26.12 on 2026-12-08. Sources: https://docs.cosmos.network/sdk/latest/release-family ; https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.2 ; https://go.dev/doc/devel/release .
- Next exact task: inspect official Buf v2 documentation and the pinned Cosmos gogoproto / grpc-gateway plugin release manifests; create a disposable CI experiment that installs those exact plugin versions in a separate tool module and runs Buf directly (without `ignite cosmos generate proto-go`). Require non-empty generated `.pb.go` files, then run `go mod tidy`, `go mod verify`, `gofmt`, `go test ./...` and `go build ./...`. If exact plugin pins cannot be established from authoritative release metadata, leave the scaffold blocked rather than guessing.


- Additional official Buf research completed 2027-01-02: Buf v2 supports remote plugins referenced with explicit version tags in `buf.gen.yaml`; its documentation confirms remote plugins are executed by the BSR and version pins make plugin selection reproducible. The docs also warn remote plugins must actually be published in the public catalog. This provides a potential way to bypass Ignite's `go tool` migration, but no proof has yet been established that the required Cosmos-specific gocosmos and grpc-gateway plugin combination is published and compatible with this template. Sources: https://buf.build/docs/generate/ ; https://buf.build/docs/generate/remote-plugins/ ; https://buf.build/docs/reference/cli/buf/generate/ . Official upstream release listings show cosmos/gogoproto v1.7.2 and grpc-gateway v2.35.0, but those tags alone do not establish compatible BSR plugin entries or prove the older generated gateway API can be replaced safely. Sources: https://github.com/cosmos/gogoproto/releases ; https://github.com/grpc-ecosystem/grpc-gateway/releases .
