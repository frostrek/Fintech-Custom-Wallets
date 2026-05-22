# System Flowcharts

This document details the critical execution flows within the PaieCash.coin system, focusing on the fiat-to-crypto on-ramp and token minting processes.

## Fiat-to-Crypto On-Ramp Flow

The following sequence diagram illustrates the lifecycle of a user purchasing PaieCash.coin (PCC) using standard fiat currency (EUR).

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Stripe
    participant CircleAPI
    participant PolygonAmoy

    User->>Frontend: Selects PCC amount to purchase
    Frontend->>Backend: Request Checkout Session
    Backend->>Stripe: Create Payment Intent (EUR)
    Stripe-->>Backend: Session URL
    Backend-->>Frontend: Redirect User to Stripe
    Frontend->>User: Display Stripe Checkout
    User->>Stripe: Complete Payment
    Stripe->>Backend: Webhook Event (payment_intent.succeeded)
    Backend->>CircleAPI: Request User Wallet Creation (SCA)
    CircleAPI-->>Backend: Wallet ID generated
    Backend->>CircleAPI: Call PCC Smart Contract (Mint function)
    CircleAPI->>PolygonAmoy: Execute On-Chain Mint Transaction
    PolygonAmoy-->>CircleAPI: Transaction Hash / Success
    CircleAPI-->>Backend: Minting Confirmed
    Backend-->>Frontend: Notify User Success
    Frontend->>User: Display Updated PCC Balance
```

## Setup and Deployment Flow

1. Admin initiates `setup-pcc.js` script in the Node.js backend environment.
2. The script calls the Circle API to create a Developer-Controlled Admin Wallet.
3. The script pauses to await manual MATIC funding via the Polygon Faucet.
4. Once funded, the script resumes and deploys the ERC-20 PCC Token Contract via Circle's Smart Contract Platform.
5. Contract address and Wallet Set ID are saved to the backend environment variables.
