# INDcoin security policy

## Current status
INDcoin is at an early development stage. There is no production network or real-money asset. Do not use experimental builds to store or transfer value.

## Never commit
- Wallet seed phrases or private keys.
- Validator signing keys or key backups.
- Passwords, access tokens or API secrets.
- Personal identity documents or private user data.
- Node configuration containing credentials.

## Reporting
Do not publish exploitable details in a public issue. Do not test systems you do not own or have explicit permission to test. Include the affected commit, environment and safe reproduction steps when reporting a concern.

## Before public testnet
Require pinned dependencies, reproducible builds, automated tests, validator key isolation, monitoring, backup/recovery procedures and an incident response plan.

## Mainnet gate
No mainnet launch before independent security review and remediation of critical and high-severity findings.