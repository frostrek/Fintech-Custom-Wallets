# Consumer Wallet Flow

This document details the user journey and interaction flow for consumers utilizing the PaieCash.coin (PCC) ecosystem via the `pcc-mint` and frontend interfaces.

## 1. Onboarding and Initial Setup

When a consumer first accesses the platform, the backend automatically provisions a Developer-Controlled Wallet for them via the Circle API. This abstracts away seed phrases and complex Web3 onboarding, allowing the user to interact with the Polygon Amoy testnet using a standard web interface.

## 2. Fiat-to-Crypto Purchasing (Stripe Integration)

Consumers can seamlessly purchase PCC tokens using standard fiat currency.

1. **Selection**: The user selects a desired purchase amount in EUR (e.g., 50 EUR).
2. **Checkout**: The application redirects the user to a secure Stripe Checkout session.
3. **Payment Processing**: The user completes the transaction using their credit card or saved payment methods.
4. **Confirmation**: Upon successful payment, a Stripe webhook (`payment_intent.succeeded`) signals the Node.js backend.

## 3. Automated Token Minting

Once the backend verifies the payment, the following automated actions occur:

1. **Calculation**: The backend calculates the PCC amount based on the `PCC_RATE` (e.g., 100 PCC per EUR) and deducts the `PCC_FEE_RATE` (2%).
2. **Minting**: A smart contract interaction is triggered via the Circle API, minting the calculated PCC tokens directly to the user's previously generated SCA wallet address on the Polygon Amoy network.
3. **Balance Update**: The frontend polls or receives a socket update reflecting the newly minted tokens in the consumer's dashboard.

## 4. Interaction and Redemption

With tokens in their wallet, the consumer can interact with the `pcc-marketplace`.

1. **Browsing**: The user views available games, merchandise, or exclusive fan experiences.
2. **Transfer**: Redeeming an item triggers an on-chain transfer of PCC from the consumer's wallet to the application's Admin Wallet.
3. **Fulfillment**: The backend listens for the confirmed transaction receipt and unlocks the digital content or queues the physical item for fulfillment.
