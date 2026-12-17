# SHIBA INU (SHIB) — Tokenomics

**Independent Educational Token Project**

| Document Information | Details |
|---|---|
| Version | 1.1 |
| Network | Ethereum Mainnet |
| Token Standard | ERC-20 |
| Contract Address | `0x95ad383c0507de262aa44c084f043e8390d4c4ce` |

---

## 1. Token Overview

| Parameter | Value |
|---|---|
| Token Name | SHIBA INU |
| Token Symbol | SHIB |
| Network | Ethereum Mainnet |
| Chain ID | 1 |
| Standard | ERC-20 |
| Decimals | 18 |
| Initial Supply | 1,000,000,000,000,000 SHIB |
| Contract Address | `0x95ad383c0507de262aa44c084f043e8390d4c4ce` |

The token is deployed on Ethereum Mainnet and follows the ERC-20 token standard.

## 2. Supply Model

The contract creates an initial supply of one quadrillion (1,000,000,000,000,000) SHIB during deployment.

There is no public minting function and no owner-controlled mechanism for increasing the token supply.

The initial supply was created during deployment. No ongoing token emission or scheduled inflation mechanism is implemented in the contract.

The total supply can decrease through the token's burn functionality.

Consequently, the initial supply represents the original amount created at deployment, not a guarantee that the current circulating or total supply will remain unchanged.

## 3. Initial Allocation

The entire initial supply was allocated to the following recipient address during deployment:

`0xb92D79fE478F6C9d6AAF78DC35C28a19331f92B3`

The allocation represents the initial contract deployment configuration.

It should not be interpreted as proof of subsequent distribution among participants, public ownership or decentralized token distribution.

Current balances and subsequent transfers can be independently inspected using the Ethereum blockchain.

## 4. Transaction Mechanics

The contract uses standard ERC-20 transfer and approval functionality.

The token supports:

- Transfers between Ethereum addresses.
- Approval of token spending allowances.
- Transfers using approved allowances.
- Balance and total supply queries.
- Token burning.

The contract does not implement:

- Built-in transfer taxes.
- Reflection rewards.
- Automatic holder redistribution.
- Staking rewards.
- Public minting functionality.
- Owner-controlled administrative minting.

There are no automatic reward or redistribution mechanisms built into the token contract.

## 5. Burning Mechanism

The contract inherits OpenZeppelin's ERC20Burnable implementation.

Token holders can burn their own tokens.

Authorized spenders may also burn tokens through the allowance-based `burnFrom` functionality, subject to the approved allowance.

Burning permanently removes tokens from the outstanding supply and reduces the total supply recorded by the contract.

Burned tokens cannot be recovered through the contract's standard functionality.

## 6. Liquidity and Decentralized Exchanges

Liquidity provision is not built into the token contract.

Any liquidity pool created in the future will be a separate decentralized exchange arrangement and will not be an automatic feature of the SHIB token contract.

Liquidity availability, pool reserves and market prices are not guaranteed by the token contract.

Liquidity providers may withdraw liquidity, and decentralized exchange participation may involve price volatility, transaction fees and impermanent loss.

The project does not promise exchange listings, guaranteed trading activity or guaranteed market liquidity.

## 7. Supply and Distribution Transparency

The initial allocation and token supply mechanics are publicly verifiable through the deployed Ethereum contract.

Relevant information can be inspected through Etherscan:

**Token Contract:**

https://etherscan.io/address/0x95ad383c0507de262aa44c084f043e8390d4c4ce

**Verified Contract Source:**

https://etherscan.io/address/0x95ad383c0507de262aa44c084f043e8390d4c4ce#code

The initial allocation should be distinguished from current ownership and distribution.

This document describes the contract's supply mechanics and does not claim that the token has been widely distributed.

## 8. Important Notice and Risks

SHIBA INU (SHIB), as described in this document, is an independent educational token project.

It is not affiliated with, endorsed by, or officially connected to the original Shiba Inu project.

Tokenomics describes the deployed contract's mechanics and does not promise financial returns, market value, exchange listings, liquidity or commercial utility.

The token is not presented as an investment product.

Anyone interacting with the token should independently verify the contract address and understand the risks associated with blockchain transactions and decentralized exchanges.

---

**Project:** Independent SHIB Educational Token Project

**Network:** Ethereum Mainnet

**Contract:** `0x95ad383c0507de262aa44c084f043e8390d4c4ce`

**Website:** https://kaimati50.github.io/shib-token-assets/

**Repository:** https://github.com/Kaimati50/shib-token-assets

**Contact:** shib.education.team@gmail.com
