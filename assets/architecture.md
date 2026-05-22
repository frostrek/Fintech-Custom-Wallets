# Architecture Diagrams

This document outlines the high-level architecture of the PaieCash.coin Fan Token System and Frostrek Fintech Solutions.

## High-Level System Architecture

The platform architecture integrates traditional fiat payment gateways with blockchain infrastructure to enable seamless fan token minting and distribution.

### Core Components

1. **Frontend Client**
   - Pure HTML/JS static client (`pcc-mint`, `pcc-marketplace`, `pcc-admin`)
   - Served via static hosting (e.g., Vercel, Netlify, or local node serve)
   - Handles user interactions and payment checkout sessions

2. **Backend Services (Node.js)**
   - API Gateway routing requests from the frontend
   - Orchestration layer for third-party services
   - Stripe Webhook listener for payment confirmation

3. **Payment Infrastructure (Stripe)**
   - Stripe Checkout for EUR fiat payments
   - Webhook integrations for async payment confirmations

4. **Blockchain Infrastructure (Circle & Polygon)**
   - Circle Developer-Controlled Wallets API
   - Smart Contract Platform for ERC-20 Token (PCC)
   - Polygon Amoy Testnet for on-chain transaction execution

## Architecture Flow

```mermaid
graph TD
    A[Frontend App] -->|Payment Intent| B(Node.js Backend)
    B -->|Create Checkout Session| C{Stripe Gateway}
    C -->|Webhook Confirmation| B
    B -->|Generate User Wallet| D[Circle API]
    D -->|Deploy/Mint PCC| E[(Polygon Amoy Testnet)]
    E -->|Transaction Receipt| D
    D -->|Update Balance| B
    B -->|Confirm Success| A
```

## Infrastructure Stack

- **Cloud Provider**: AWS
- **Database**: PostgreSQL
- **Caching**: Redis
- **Application Server**: Node.js (v18+)
- **Blockchain**: Polygon (MATIC-AMOY)
