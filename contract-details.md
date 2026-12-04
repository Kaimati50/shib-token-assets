# SHIBA INU (SHIB) — Contract Details

## 1. Deployment Information

| Parameter | Value |
|---|---|
| Network | Ethereum Mainnet |
| Chain ID | 1 |
| Token Name | SHIBA INU |
| Token Symbol | SHIB |
| Token Standard | ERC-20 |
| Contract Address | `0x95ad383c0507de262aa44c084f043e8390d4c4ce` |
| Deployment Method | CREATE2 via a factory contract |
| Source Verification | Verified on Etherscan — Exact Match |

## 2. Compiler Configuration

| Parameter | Value |
|---|---|
| Compiler | Solidity |
| Compiler Version | 0.8.24 |
| Optimization | Enabled |
| Optimizer Runs | 200 |
| EVM Version | Shanghai |
| License | MIT |
| Dependency | OpenZeppelin Contracts 5.0.2 |

## 3. Factory Information

The token was deployed through a deterministic deployment factory.

Factory address:

`0xfd47b00c11e318a83ae80a3f96c7061e0860a24a`

Factory deployment transaction:

`0xd9c90eea40bbf03dc8730f8ce38573b1dfb96a16bad2e7f11568984b0df29abe`

## 4. Token Deployment Transaction

`0xb147f60d80ff06b325dc5e10af20326690c5a34d172a15c76837a4811a2a31bc`

## 5. Contract Characteristics

The deployed token contract:

- Implements ERC-20 functionality.
- Supports token burning.
- Has no public mint function.
- Has no owner-controlled minting mechanism.
- Does not implement transfer taxes.
- Does not include staking or reflection rewards.

## 6. Verification

The contract source code was submitted to Etherscan using Solidity Standard JSON Input.

Etherscan reported a successful matching bytecode and ABI verification.

The deployed runtime bytecode was also independently compared against a fresh local compilation.

## 7. Important Notice

This is an independent educational project and is not affiliated with the original Shiba Inu project.

Contract verification confirms source-code correspondence. It does not constitute a security audit or guarantee the safety of third-party integrations.
