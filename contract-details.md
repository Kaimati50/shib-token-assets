# SHIBA INU (SHIB) — Contract Details

**Independent Educational Token Project**

| Document Information | Details |
|---|---|
| Version | 1.1 |
| Network | Ethereum Mainnet |
| Chain ID | 1 |
| Token Standard | ERC-20 |
| Contract Address | `0x95ad383c0507de262aa44c084f043e8390d4c4ce` |

---

## 1. Deployment Information

| Parameter | Value |
|---|---|
| Network | Ethereum Mainnet |
| Chain ID | 1 |
| Token Name | SHIBA INU |
| Token Symbol | SHIB |
| Token Standard | ERC-20 |
| Decimals | 18 |
| Initial Supply | 1,000,000,000,000,000 SHIB |
| Contract Address | `0x95ad383c0507de262aa44c084f043e8390d4c4ce` |
| Deployment Method | CREATE2 via a factory contract |
| Source Verification | Verified on Etherscan |

The token contract was deployed on Ethereum Mainnet using a deterministic deployment process involving a CREATE2 factory.

The deployed contract address and deployment transaction can be independently inspected using Etherscan.

**Verified Contract:**

https://etherscan.io/address/0x95ad383c0507de262aa44c084f043e8390d4c4ce#code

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

These are the compilation settings supplied for the verified contract.

## 3. Factory Information

The token was deployed through a deterministic deployment factory.

**Factory Address:**

`0xfd47b00c11e318a83ae80a3f96c7061e0860a24a`

**Factory Deployment Transaction:**

`0xd9c90eea40bbf03dc8730f8ce38573b1dfb96a16bad2e7f11568984b0df29abe`

The CREATE2 deployment mechanism allows a contract address to be determined from the factory address, deployment salt and contract initialization code before deployment.

**Factory on Etherscan:**

https://etherscan.io/address/0xfd47b00c11e318a83ae80a3f96c7061e0860a24a

## 4. Token Deployment Transaction

The token deployment transaction is:

`0xb147f60d80ff06b325dc5e10af20326690c5a34d172a15c76837a4811a2a31bc`

**View Deployment Transaction:**

https://etherscan.io/tx/0xb147f60d80ff06b325dc5e10af20326690c5a34d172a15c76837a4811a2a31bc

## 5. Contract Characteristics

The deployed token contract:

- Implements standard ERC-20 functionality.
- Supports token burning through OpenZeppelin's ERC20Burnable implementation.
- Has no public mint function.
- Has no owner-controlled minting mechanism.
- Does not implement transfer taxes.
- Does not include staking or reflection rewards.
- Does not implement automatic token redistribution.

The initial supply was created during deployment and allocated to the initial recipient address.

Token burning permanently reduces the outstanding total supply.

The contract does not provide an administrative mechanism for increasing the token supply after deployment.

## 6. Source Code Verification

The contract source code was submitted to Etherscan using Solidity Standard JSON Input.

Etherscan successfully verified the submitted source code against the deployed contract using the specified compilation configuration.

The project team also performed an internal comparison between the deployed runtime bytecode and a fresh local compilation.

This comparison was conducted as a project-level technical verification step. It was not an independent third-party security assessment.

Source-code verification establishes correspondence between the submitted source and deployed contract bytecode under the relevant compilation settings. It does not establish that the contract is free from vulnerabilities.

**Verified Contract Source:**

https://etherscan.io/address/0x95ad383c0507de262aa44c084f043e8390d4c4ce#code

## 7. Contract Functionality

The contract supports standard ERC-20 functions, including:

- `transfer`
- `approve`
- `transferFrom`
- `balanceOf`
- `totalSupply`
- `allowance`

It also supports the burning functionality provided by OpenZeppelin's ERC20Burnable extension:

- `burn`
- `burnFrom`

These functions provide the token's basic transfer, allowance, balance, supply and burning functionality.

## 8. Security Considerations

The contract uses established OpenZeppelin ERC-20 components.

However, the following distinctions are important:

- Etherscan source verification is not a security audit.
- Internal bytecode comparison is not an independent security assessment.
- No independent third-party smart-contract security audit is currently claimed.
- Wallet security, private-key management and third-party integrations remain separate considerations.

Users should independently verify the contract address before interacting with the token.

## 9. Important Notice

This is an independent educational project and is not affiliated with, endorsed by, or officially connected to the original Shiba Inu project.

Contract verification confirms source-code correspondence. It does not constitute a security audit or guarantee the safety of third-party integrations, wallets, decentralized exchanges or other external services.

The token is an educational experiment and does not promise financial returns, commercial utility, exchange listings or market liquidity.

---

**Project:** Independent SHIB Educational Token Project

**Network:** Ethereum Mainnet

**Contract:** `0x95ad383c0507de262aa44c084f043e8390d4c4ce`

**Website:** https://kaimati50.github.io/shib-token-assets/

**Repository:** https://github.com/Kaimati50/shib-token-assets

**Contact:** shib.education.team@gmail.com
