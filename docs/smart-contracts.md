# Smart Contracts

This document details the on-chain architecture and specifications for the PaieCash.coin (PCC) ecosystem.

## Overview

The PCC token is an ERC-20 compliant utility token deployed on the Polygon blockchain (currently operating on the Amoy testnet for validation). It acts as the primary medium of exchange within the Frostrek Fintech ecosystem and the fan marketplace.

## Contract Specifications

- **Standard**: ERC-20
- **Network**: Polygon Amoy Testnet (`MATIC-AMOY`)
- **Deployment Platform**: Circle Smart Contract Platform
- **Role Control**: The contract is deployed and managed by the central `ADMIN_WALLET_ID`, which holds the `MINTER_ROLE`.
- **Decimals**: Standard 18 decimal places for granular divisibility.

## Deployment Process (`setup-pcc.js`)

The backend setup script handles the autonomous deployment of the smart contract.

1. **Admin Creation**: An enterprise Developer-Controlled Wallet is created.
2. **Funding**: Manual intervention is required to fund the Admin address via the Polygon Faucet to cover gas costs for contract deployment.
3. **Execution**: The script uses Circle's Smart Contract Platform API to deploy the PCC contract, returning the transaction hash and the resulting `PCC_CONTRACT_ADDRESS`.

## On-Chain Operations

### Minting
Minting is restricted and programmatically triggered exclusively via the Node.js backend following a verified Stripe webhook payment success. Tokens are minted directly into the user's uniquely generated Developer-Controlled Wallet.

### Transfers
Users interact with the frontend (`pcc-marketplace`) to trigger transfers. The frontend signs intents, and the backend utilizes Circle's API to execute the transfer from the user's wallet to the merchant or admin treasury, paying the underlying MATIC gas fees automatically to ensure a frictionless user experience.
