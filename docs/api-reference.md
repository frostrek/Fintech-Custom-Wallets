# API Reference

This document provides a technical overview of the backend API endpoints and required environment configurations for the PaieCash.coin infrastructure.

## Environment Variables Configuration

The Node.js backend requires strict configuration to interface with external providers securely. A `.env` file must be present in the `backend` directory.

### External Providers
- `CIRCLE_API_KEY`: API Key generated from console.circle.com.
- `CIRCLE_ENTITY_SECRET`: Registered 32-byte hex string for cryptographic operations.
- `STRIPE_SECRET_KEY`: Test/Live secret key (`sk_test_...`).
- `STRIPE_WEBHOOK_SECRET`: Endpoint secret for payload verification (`whsec_...`).

### System State (Generated via setup-pcc.js)
- `ADMIN_WALLET_ID`: The Circle wallet ID acting as the treasury.
- `ADMIN_ADDRESS`: The Polygon Amoy MATIC address for the admin wallet.
- `PCC_CONTRACT_ADDRESS`: The deployed ERC-20 token address.
- `WALLET_SET_ID`: The identifier for the user wallet group.

### Application Settings
- `PORT`: Standard runtime port (Default: 3001).
- `FRONTEND_URL`: Allowed CORS origin (Default: http://localhost:3000).
- `PCC_RATE`: Conversion rate for EUR to PCC (Default: 100).
- `PCC_FEE_RATE`: Platform percentage fee deducted from mint (Default: 0.02).
- `BLOCKCHAIN`: Target network for Circle API operations (Default: MATIC-AMOY).

## Core Endpoints

### `POST /webhook`
**Description**: Listens for Stripe events to trigger automated on-chain actions.
**Payload**: Standard Stripe Event Object.
**Security**: Verified using `STRIPE_WEBHOOK_SECRET`.
**Action**: On `payment_intent.succeeded`, triggers the internal Circle minting logic to issue PCC to the corresponding user wallet.

### Web3 Operations (Internal)
All Web3 interactions are currently handled server-side to abstract complexity from the frontend. The backend utilizes the Circle API to:
1. Create new User Wallets within the `WALLET_SET_ID`.
2. Construct and sign transactions using the `CIRCLE_ENTITY_SECRET`.
3. Submit contract execution requests to mint PCC on `MATIC-AMOY`.
