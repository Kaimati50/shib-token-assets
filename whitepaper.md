# SHIBA INU (SHIB)
## Project Whitepaper

**Independent Educational Token Project**

| Document Information | Details |
|---|---|
| Version | 1.1 |
| Network | Ethereum Mainnet |
| Token Standard | ERC-20 |
| Contract Address | `0x95ad383c0507de262aa44c084f043e8390d4c4ce` |
| Project Website | https://kaimati50.github.io/shib-token-assets/ |
| Project Repository | https://github.com/Kaimati50/shib-token-assets |

---

## 1. Introduction

SHIBA INU (SHIB) is an independent educational cryptocurrency project initiated by three contributors to explore blockchain technology, smart-contract development, token deployment and decentralized finance.

The project uses the Ethereum blockchain and the ERC-20 token standard as a practical environment for studying token creation, deployment, wallet integration and blockchain interactions.

This project is independent and is not affiliated with, endorsed by, or officially connected to the original Shiba Inu project or its developers.

## 2. Project Objectives

The primary objectives are educational and experimental:

- Explore ERC-20 token development.
- Understand smart-contract deployment on Ethereum.
- Learn deterministic contract deployment using CREATE2.
- Explore wallet integration and token management.
- Understand decentralized exchanges and liquidity pools.
- Provide a practical environment for contributors to learn about blockchain technology.

The project does not currently promise commercial utility, financial returns, exchange listings or any particular token value.

## 3. Project Scope and Related Game Development Research

The SHIB Educational Token Project is a standalone blockchain learning experiment.

The founding group is also researching game development and exploring how blockchain technology may be applied to future gaming projects.

The current SHIB token is being used to study token deployment, wallet integration, transfers, decentralized exchange mechanics and other blockchain interactions.

It is not being presented as the finalized in-game currency of a completed or publicly launched game.

If a future game project proceeds to production and requires an in-game digital currency, that project may use a separate token designed specifically for its requirements.

There is currently no claim that a completed game, commercial gaming platform or production in-game token exists.

## 4. Founding Team

The project was initiated by three contributors with responsibilities spanning blockchain research, project coordination, security considerations and project financing.

### J. Ibrahim — Solidity Development and Research

Responsible for project research, adapting and configuring the Solidity smart contract, deployment, and exploring blockchain infrastructure and token mechanics.

[GitHub Profile](https://github.com/Kaimati50)

### Richard Ngugi — Project Coordination and Security

Responsible for coordinating project activities, supporting technical oversight, and contributing to project security considerations.

### R. Mwangi — Finance

Provided financial support for the project, enabling its development, deployment and ongoing research.

These descriptions identify project responsibilities and contributions. They do not imply independent security certification, professional security auditing or external professional endorsement.

## 5. Token Information

| Attribute | Details |
|---|---|
| Token Name | SHIBA INU |
| Symbol | SHIB |
| Blockchain | Ethereum Mainnet |
| Chain ID | 1 |
| Token Standard | ERC-20 |
| Decimals | 18 |
| Initial Total Supply | 1,000,000,000,000,000 SHIB |
| Contract Address | `0x95ad383c0507de262aa44c084f043e8390d4c4ce` |

The token contract is deployed on Ethereum Mainnet.

[View SHIB on Etherscan](https://etherscan.io/address/0x95ad383c0507de262aa44c084f043e8390d4c4ce)

## 6. Token Economics

The initial token supply is one quadrillion (1,000,000,000,000,000) SHIB.

The token uses 18 decimal places, following the standard ERC-20 convention.

The contract does not include a public minting function. The initial supply was created during deployment and allocated to the initial recipient address.

The contract supports token burning. Consequently, the total supply may decrease when tokens are burned.

There are no built-in transaction taxes, reflection rewards or automatic redistribution mechanisms.

The initial allocation should not be interpreted as evidence of a decentralized token distribution.

## 7. Smart Contract Architecture

The SHIB token contract is implemented in Solidity and uses OpenZeppelin's ERC-20 and ERC20Burnable implementations.

The contract supports standard ERC-20 functionality:

- `transfer`
- `approve`
- `transferFrom`
- `balanceOf`
- `totalSupply`
- `allowance`

It also supports burning through the ERC20Burnable extension.

The contract does not implement an owner-controlled administrative minting mechanism.

### Technical Build Information

| Component | Configuration |
|---|---|
| Solidity Compiler | 0.8.24 |
| OpenZeppelin Contracts | 5.0.2 |
| Optimizer | Enabled |
| Optimizer Runs | 200 |
| EVM Target | Shanghai |
| License | MIT |

The project team compared the deployed contract's runtime bytecode against a fresh compilation as an internal verification step.

This comparison was performed by the project team and was not an independent third-party security assessment.

The contract source code has also been successfully verified on Etherscan.

## 8. Deployment and Verification

The token was deployed through a deterministic deployment process using CREATE2.

The deployment process was designed to make it possible to calculate the token contract address before deployment.

The following details identify the deployed token:

**Token Contract:**

`0x95ad383c0507de262aa44c084f043e8390d4c4ce`

**Deployment Transaction:**

`0xb147f60d80ff06b325dc5e10af20326690c5a34d172a15c76837a4811a2a31bc`

**Ethereum Explorer:**

[View verified contract on Etherscan](https://etherscan.io/address/0x95ad383c0507de262aa44c084f043e8390d4c4ce#code)

## 9. Distribution

The entire initial supply was allocated to the deployment's initial recipient address:

`0xb92D79fE478F6C9d6AAF78DC35C28a19331f92B3`

The project does not claim that this allocation represents a decentralized distribution.

Token holders should independently verify balances and transfers using the Ethereum blockchain.

The initial allocation does not imply that tokens have been distributed to a wider community or made available through a public sale.

## 10. Liquidity and Decentralized Exchanges

The project may experiment with decentralized exchange liquidity pools as part of its educational objectives.

No established liquidity pool or minimum liquidity level is promised by this document.

Any future liquidity provision will be voluntary and subject to the decisions of the participating group.

Liquidity can be withdrawn by liquidity providers, and token prices may fluctuate significantly where trading is available.

The project does not guarantee exchange listings, market availability or the ability to buy or sell the token.

## 11. Security and Risks

The smart contract uses established OpenZeppelin components and has undergone source verification and an internal bytecode comparison.

However, source verification is not equivalent to a professional security audit.

The project has not been represented as independently audited by a professional smart-contract security firm.

Participants should understand the following risks:

- Smart-contract vulnerabilities may exist.
- Wallets and private keys can be compromised.
- Ethereum transaction fees can fluctuate.
- Tokens may have little or no market liquidity.
- Token prices, if trading occurs, may be volatile.
- Sending tokens to an incorrect address may result in permanent loss.
- There is no guarantee of future development, adoption or value.

Participants should never share private keys or recovery phrases.

## 12. Roadmap

The project follows an educational roadmap rather than a commercial launch schedule.

### Phase 1 — Smart Contract Development

- Develop and configure the ERC-20 token.
- Deploy the contract to Ethereum Mainnet.
- Verify the deployed source code.

### Phase 2 — Project Documentation

- Publish project information.
- Document token economics and contract functionality.
- Publish project artwork and supporting materials.

### Phase 3 — Wallet and Community Integration

- Add the token to compatible wallets.
- Explore token metadata and logo visibility.
- Allow project participants to interact with the token.

### Phase 4 — Decentralized Exchange Experiments

- Study liquidity pools.
- Explore the mechanics of providing and withdrawing liquidity.
- Document the risks associated with decentralized trading.

These phases are educational objectives, not guaranteed deliverables.

Related game-development research remains exploratory and is separate from the current token project. Any future production game or associated digital currency would be subject to separate development decisions.

## 13. Contact and Project Resources

**Project:** Independent SHIB Educational Token Project

**Website:** https://kaimati50.github.io/shib-token-assets/

**GitHub Repository:** https://github.com/Kaimati50/shib-token-assets

**Public Contact Email:** shib.education.team@gmail.com

**Network:** Ethereum Mainnet

**Contract:** `0x95ad383c0507de262aa44c084f043e8390d4c4ce`

## 14. Disclaimer

SHIBA INU (SHIB), as described in this document, is an independent educational project.

It is not the original Shiba Inu cryptocurrency and has no official relationship with the original project's developers, community or organizations.

The token is not presented as an investment product, and no promise of profit, appreciation, liquidity or exchange listing is made.

This document is informational and does not constitute financial, legal or investment advice.

Participation is voluntary. Anyone interacting with the token should conduct their own research and understand the technical and financial risks.

---

**Independent Educational Token Project**

Ethereum Mainnet · ERC-20

Contract Address: `0x95ad383c0507de262aa44c084f043e8390d4c4ce`
