# Compliance and Security

This document outlines the regulatory and security frameworks applied within the Frostrek Fintech Solutions and PaieCash.coin platform.

## Regulatory Adherence

Handling fiat-to-crypto on-ramps requires strict adherence to global financial regulations.

### KYC/AML via Stripe
The platform abstracts initial consumer Know Your Customer (KYC) and Anti-Money Laundering (AML) checks by leveraging Stripe Checkout. 
- Stripe's built-in fraud detection (Radar) and identity verification systems act as the primary defense against illicit financial activity.
- The Node.js backend only provisions a Web3 wallet and mints tokens after Stripe confirms the legitimacy of the fiat transaction.

### Non-Custodial Architecture (Developer-Controlled Wallets)
By utilizing Circle's Developer-Controlled Wallets, the platform maintains a robust security posture.
- Users do not hold raw private keys, reducing the risk of phishing or key theft.
- The `CIRCLE_ENTITY_SECRET` ensures that backend transaction signing is cryptographically secure, protecting the platform from unauthorized minting or administrative actions.

## Transaction Security

### Webhook Verification
All Stripe webhooks received at the `/webhook` endpoint are verified using the `STRIPE_WEBHOOK_SECRET`. This prevents malicious actors from spoofing successful payment events to illegitimately mint PCC tokens.

### Environment Security
The `.env` file containing critical keys (`CIRCLE_API_KEY`, `STRIPE_SECRET_KEY`) is strictly excluded from version control via `.gitignore`. Production deployments use secure secrets managers (e.g., AWS Secrets Manager or Vercel Environment Variables).

## Audit Trails

Because PCC is deployed on the public Polygon network (Amoy testnet), an immutable audit trail of all token mints, transfers, and balances is inherently available via block explorers (e.g., Polygonscan). This ensures complete transparency for user balances and merchant settlements.
