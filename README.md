# INDcoin

**IND** is an independent blockchain project. The goal is to build a real, independently operated Proof-of-Stake network—not just issue a token on somebody else's chain.

> **Development status:** Early project setup. No live network, public testnet, mainnet, exchange listing, or real-money coin exists yet. Do not send funds or treat future prototype balances as having monetary value.

## Project parameters

| Item | Decision |
|---|---|
| Project | INDcoin |
| Native asset | IND |
| Base denomination | uind |
| Display precision | 6 decimals (1 IND = 1,000,000 uind) |
| Address prefix | ind |
| Consensus | Proof of Stake |
| Framework | Cosmos SDK |
| Consensus engine | CometBFT |
| Language | Go |
| Local chain ID | indcoin-local-1 |
| Planned testnet chain ID | indcoin-testnet-1 |

## Intended architecture

- **Cosmos SDK:** accounts, balances, fees, staking and governance.
- **CometBFT:** block production and consensus between validators.
- **Go:** blockchain node implementation.
- **CosmJS + React/TypeScript:** planned browser wallet.
- **Explorer:** planned read-only view of blocks, transactions and validators.

## Build sequence

1. Select and pin a mutually compatible supported Go, Cosmos SDK and CometBFT release set.
2. Generate and run a reproducible local chain.
3. Test accounts, signed transfers, fees and balances using test coins only.
4. Add staking, validators and governance.
5. Add automated tests, CI and reproducible builds.
6. Build a browser wallet and block explorer.
7. Operate a public testnet with independent validators.
8. Complete external security, operational and legal reviews before considering mainnet.

## Important limits

GitHub Pages can host a website, wallet frontend or explorer frontend. It cannot run blockchain validators or keep a blockchain node online. A public network needs independently operated, continuously available nodes and secure validator key management.

Free tools can help with early development, but free hosting is not a dependable long-term home for a public blockchain.

## Project documents

- [Chain specification](docs/CHAIN_SPEC.md)
- [Development roadmap](docs/ROADMAP.md)
- [Security policy](SECURITY.md)

Never commit private keys, seed phrases, validator keys, passwords or API tokens.
