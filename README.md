# Miguel Tavares

I maintain [Soul of Satoshi’s Ethereum bridge contracts](https://github.com/SOS-Soul-of-Satoshi/sos-contracts) and contribute to [Soup](https://github.com/MakazhanAlpamys/Soup). I work on applied cryptography and machine learning systems. I like tests that tell us exactly where an assumption breaks, whether it’s a proof accepted on the wrong chain or a performance gain that disappears on another GPU.

## Soul of Satoshi · Primary maintainer

I maintain the [MIT-licensed Solidity contracts](https://github.com/SOS-Soul-of-Satoshi/sos-contracts/tree/main/src), their tests and the release process. The bridge checks proofs of events on Soul of Satoshi before minting wrapped tokens on Ethereum. The [regression tests](https://github.com/SOS-Soul-of-Satoshi/sos-contracts/blob/main/test/SOSBridge.t.sol) cover replay rejection, binding a proof to its intended deployment, and changes to the validator set.

I’ve published [three testnet releases](https://github.com/SOS-Soul-of-Satoshi/sos-contracts/releases). The [latest signed tag](https://github.com/SOS-Soul-of-Satoshi/sos-contracts/releases/tag/v0.3.2-testnet.1) records a change to the release signing key. The contracts are unaudited and the Sepolia deployment has explicit limits on deposits and total value.

## Soup · 15 merged pull requests

I contribute to [Soup’s training code and benchmarks](https://github.com/MakazhanAlpamys/Soup/pulls?q=is%3Apr+is%3Amerged+author%3AShutaru) as an external contributor.

- [Qwen3.5 MoE layer streaming](https://github.com/MakazhanAlpamys/Soup/pull/426) accounts for layers with different weights instead of assuming every layer looks like the first.
- [Mixed-precision QuEST training](https://github.com/MakazhanAlpamys/Soup/pull/1105) preserves the calibration settings needed to resume training. I also published the [earlier failed experiment](https://github.com/MakazhanAlpamys/Soup/pull/856).
- [Reproducible benchmarks](https://github.com/MakazhanAlpamys/Soup/pull/2644) let reviewers check the numbers without downloading the full archive. The [follow-up](https://github.com/MakazhanAlpamys/Soup/pull/3010) reports both a failed RTX 5090 Laptop run and a positive result on a second RTX 3090. The latter used a different retention strategy from the one requested in the issue.

## Cryptography and research

- **[Soul of Satoshi whitepaper](https://soulofsatoshi.com/wp/)** · Our team documents ML-DSA-65 signatures, ML-KEM-1024 for private notes, and the classical cryptography still needed at the Ethereum boundary. The [specification source](https://github.com/SOS-Soul-of-Satoshi/sos-node/tree/main/whitepaper) and [test evidence](https://github.com/SOS-Soul-of-Satoshi/sos-node/tree/main/evidence/v0.3.4-testnet) are public. The full node implementation remains private. In one six-hour, four-validator lab run, the team recorded 73 fault events and zero violations across 21,600 invariant checks.
- **[KemLock](https://github.com/KemLockWallet)** · At Kotav Labs, I work on a self-custody wallet that uses ML-KEM to protect private notes. The wallet is in beta, unaudited and closed source.
- **[Bitcoin Quantum Migration Lab](https://github.com/Shutaru/bitcoin-quantum-migration-lab)** · My public proposal for evaluating migration options for Bitcoin wallets and custodians. The repository contains a technical plan and threat model. The Bitcoin implementation has yet to start.

## Tools and workflow

I built [OpenAPI Boundary Review](https://github.com/Shutaru/openapi-boundary-review), an offline tool that turns an API description into a worksheet for reviewing authorization and tenant boundaries.

I use Codex to check release instructions against clean builds, reproduce tests and compare benchmark reports with the evidence behind them. I review changes and sign off on releases myself.
