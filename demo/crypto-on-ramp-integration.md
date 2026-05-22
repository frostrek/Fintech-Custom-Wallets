# Crypto On-Ramp Integration

This document explains the technical implementation of the fiat-to-crypto on-ramp, bridging traditional finance (Stripe) with Web3 infrastructure (Circle & Polygon).

## Core Components

The on-ramp relies on securely passing state between three isolated systems:
1. **The Client (Frontend)**
2. **The Fiat Gateway (Stripe)**
3. **The Web3 Minting Engine (Circle API & Node.js Backend)**

## Integration Lifecycle

### 1. Payment Initialization
The user selects a purchase tier on the frontend. The Node.js backend creates a Stripe Payment Intent, specifying the amount in EUR and storing critical metadata (e.g., the user's local session ID or email).

```javascript
// Example representation of Stripe Intent Creation
const paymentIntent = await stripe.paymentIntents.create({
  amount: 5000, // 50.00 EUR
  currency: 'eur',
  metadata: { target_asset: 'PCC' }
});
```

### 2. Secure Checkout
The frontend utilizes Stripe Elements or Stripe Checkout to securely capture the user's payment details. This ensures the application remains PCI compliant, as raw credit card data never touches the Frostrek servers.

### 3. Webhook Verification
Upon successful payment, Stripe fires an asynchronous webhook event (`payment_intent.succeeded`) to the backend's `/webhook` endpoint. Local development testing utilizes the Stripe CLI (`stripe listen --forward-to localhost:3001/webhook`) and a `STRIPE_WEBHOOK_SECRET` to cryptographically verify the payload signature.

### 4. Token Calculation and Minting
The backend calculates the token yield based on environment variables:
- `PCC_RATE`: 100
- `PCC_FEE_RATE`: 0.02 (2% processing fee)

For a 50 EUR purchase: `(50 * 100) * (1 - 0.02) = 4900 PCC`

The backend then executes a contract call via Circle's Smart Contract Platform to mint 4900 PCC directly to the user's Developer-Controlled Wallet address on the Polygon Amoy testnet.
