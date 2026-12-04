# SHIBA INU (SHIB) — Tokenomics

## 1. Token Overview

| Parameter | Value |
|---|---|
| Token Name | SHIBA INU |
| Token Symbol | SHIB |
| Network | Ethereum Mainnet |
| Standard | ERC-20 |
| Decimals | 18 |
| Initial Supply | 1,000,000,000,000,000 SHIB |
| Contract Address | `0x95ad383c0507de262aa44c084f043e8390d4c4ce` |

## 2. Supply Model

The contract creates an initial supply of one quadrillion SHIB during deployment.

There is no public mint function and no owner-controlled mechanism for increasing the supply.

The total supply can decrease through the token's burn functionality.

## 3. Initial Allocation

The initial supply was allocated to:

`0xb92D79fE478F6C9d6AAF78DC35C28a19331f92B3`

The allocation represents the initial contract deployment configuration. It should not be interpreted as proof of subsequent distribution among participants.

## 4. Transaction Mechanics

The contract uses standard ERC-20 transfer and approval functionality.

There are:
- No built-in transfer taxes.
- No reflection rewards.
- No automatic holder redistribution.
- No staking rewards built into the contract.
- No public minting functionality.

## 5. Burning

The contract inherits OpenZeppelin's ERC20Burnable implementation.

Token holders can burn their own tokens. Authorized spenders may also burn tokens through the allowance-based burn functionality.

Burning permanently reduces the total supply.

## 6. Liquidity

Liquidity provision is not built into the token contract.

Any liquidity pool created in the future will be a separate decentralized exchange arrangement.

Liquidity availability, pool reserves and market prices are not guaranteed by the token contract.

## 7. Important Notice

This is an independent educational token project. It is not affiliated with the original Shiba Inu project.

Tokenomics describes the deployed contract's mechanics and does not promise financial returns, market value or exchange listings.
