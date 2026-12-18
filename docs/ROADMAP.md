# INDcoin development roadmap

## Stage 0 — Foundation
- [x] Create repository and record initial chain specification.
- [ ] Pin compatible Go, Cosmos SDK and CometBFT versions.
- [ ] Generate the executable Cosmos SDK application.
- [ ] Add automated build and test workflow.

## Stage 1 — Local chain
- [ ] Build the node binary reproducibly.
- [ ] Initialize indcoin-local-1 and start a local node.
- [ ] Create test accounts and verify balances.
- [ ] Test signed transfers, fees, insufficient funds and replay protection.

**Exit condition:** A clean checkout can build and run the local chain, and automated tests pass.

## Stage 2 — Proof of Stake
- [ ] Configure staking, validator registration and delegation.
- [ ] Test unbonding, slashing and governance.
- [ ] Document validator key security, backups and recovery.
- [ ] Test multiple independent local validator processes.

## Stage 3 — Developer tools
- [ ] Add beginner-friendly command guide.
- [ ] Add genesis generation, CI and reproducible release builds.
- [ ] Add node health checks, metrics and a read-only explorer.

## Stage 4 — Browser wallet
- [ ] Build React + TypeScript frontend with CosmJS.
- [ ] Show addresses, balances, fees and transaction history.
- [ ] Require explicit confirmation before signing.
- [ ] Keep seed phrases and private keys on the user's device.

## Stage 5 — Public testnet
- [ ] Publish testnet configuration and genesis.
- [ ] Recruit independent validator operators.
- [ ] Add monitoring, incident response and upgrade procedures.
- [ ] Test backups, recovery and network restarts.

## Stage 6 — Mainnet readiness
- [ ] Complete an independent security audit.
- [ ] Review consensus, governance and economic parameters.
- [ ] Verify validator diversity and operational readiness.
- [ ] Complete legal and regulatory review.
- [ ] Make a separate public launch decision.

A local demo, public testnet and secure public mainnet are different engineering milestones. Do not skip stages.