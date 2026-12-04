# SHIBA INU (SHIB) — Security and Risk Disclosure

## 1. Contract Verification

The token contract has been verified on Etherscan with an exact bytecode and ABI match.

Verification confirms that the published source corresponds to the deployed contract. It does not constitute an independent security audit.

## 2. Contract Design

The deployed token uses OpenZeppelin ERC-20 and ERC20Burnable implementations.

The contract has:
- No owner-controlled minting function.
- No public mint function.
- No transfer tax mechanism.
- No automatic holder redistribution.
- No built-in staking or reward system.

## 3. Supply Controls

The initial supply is minted during deployment.

The contract does not provide a function to increase the supply after deployment.

The burn functionality allows tokens to be permanently destroyed, reducing total supply.

## 4. Administrative Permissions

The token contract does not implement an owner or administrator role.

There are no owner-only functions for changing token parameters or modifying transfer rules.

## 5. External Risks

Users should understand that risks can arise outside the token contract, including:

- Wallet security and compromised private keys.
- Phishing websites and malicious token approvals.
- Decentralized exchange smart-contract vulnerabilities.
- Liquidity shortages and price volatility.
- Network congestion and transaction fees.
- Third-party applications and infrastructure.

## 6. Liquidity Disclaimer

The existence of a deployed token does not guarantee an active market.

Any liquidity pool established separately may have limited reserves, changing prices or insufficient liquidity for a particular transaction.

Liquidity providers may experience impermanent loss.

## 7. Educational Project Disclaimer

This project was created by a group of friends for educational and experimental purposes.

It is independent of the original Shiba Inu project and is not endorsed by its developers.

No investment returns, exchange listings, market value or future utility are promised.

Users should independently review the contract and understand the risks before interacting with it.
