# INDcoin chain specification

INDcoin is an independent Proof-of-Stake blockchain project built with Cosmos SDK, CometBFT and Go.

- Native asset: IND
- Base denomination: uind
- Precision: 6 decimals (1 IND = 1,000,000 uind)
- Address prefix: ind
- Local chain ID: indcoin-local-1
- Planned testnet chain ID: indcoin-testnet-1

Exact mutually compatible, supported Go, Cosmos SDK and CometBFT versions must be selected and pinned before generating the executable scaffold.

All balances and fees must use integer uind; never floating-point arithmetic. The first milestone is a reproducible local chain with tested accounts, signatures, transfers and fees. Public testnet and mainnet are later, separate milestones. No live network, real-money coin, token sale or exchange listing exists at this stage.
