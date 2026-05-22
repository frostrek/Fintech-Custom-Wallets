# Technical Architecture

This document provides a deep dive into the software architecture of the Frostrek Fintech Solutions suite and the PaieCash.coin deployment.

## System Design

The platform is designed as a decoupled, microservices-friendly architecture, separating the presentation layer from the secure financial orchestration layer.

### 1. Presentation Layer (Frontend)
- **Framework**: Pure HTML/JS with React components (`theirs_games.jsx`, `theirs_hero.jsx`).
- **Styling**: TailwindCSS for rapid, responsive UI development.
- **Hosting**: Served statically via Node (e.g., `npx serve -p 3000`) or standard CDNs.
- **Responsibility**: Presenting the wallet UI, rendering marketplace items, and initiating Stripe Checkout sessions.

### 2. Orchestration Layer (Node.js Backend)
- **Runtime**: Node.js v18+
- **Configuration**: Environment variables mapped to `.env` (Port 3001).
- **Responsibility**: 
  - Routing API requests from the frontend.
  - Generating Stripe Payment Intents.
  - Listening for asynchronous Stripe Webhooks.
  - Managing Circle Wallet sets and triggering smart contract executions.

### 3. Financial Gateways
- **Fiat Infrastructure**: Stripe. Handles EUR credit card processing, compliance, and webhook dispatch.
- **Web3 Infrastructure**: Circle APIs. Handles Developer-Controlled Wallet generation, Entity Secret management, and abstracting gas fees.

### 4. Settlement Layer (Blockchain)
- **Network**: Polygon Amoy Testnet (`MATIC-AMOY`). Chosen for low gas costs, EVM compatibility, and high throughput.
- **Asset**: ERC-20 Smart Contract (PCC Token).

## Scalability and Future Proofing

The current architecture serves as a robust baseline. By decoupling the static frontend from the Node.js backend, the platform can scale the UI via Edge CDNs, while the backend can be containerized using Docker (via the provided `docker-compose.yml`) and scaled horizontally across AWS ECS or Kubernetes clusters to handle high-volume ticket sales or token minting events.
