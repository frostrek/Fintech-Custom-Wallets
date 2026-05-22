# High-Fidelity UI/UX Mockups

This document describes the design specifications and user interface architecture for the Frostrek Fintech Solutions and PaieCash.coin web applications.

## Design Philosophy

The applications follow a clean, modern, and high-trust financial aesthetic. The primary goal is to ensure complex blockchain interactions feel as seamless and native as traditional banking applications.

## Core Application Views

### 1. The Consumer Wallet (pcc-mint / frontend)
- **Dashboard View**: Displays the user's current PCC token balance and recent transaction history.
- **Top-Up Interface**: A streamlined form allowing users to select preset fiat amounts (e.g., 10 EUR, 50 EUR, 100 EUR) or enter a custom amount.
- **Conversion Rate Display**: Real-time display of the PCC rate (Current System Default: 100 PCC per EUR) and transparent fee breakdown (Fee Rate: 2%).
- **Checkout Modal**: Embedded Stripe elements for a secure, uninterrupted payment flow.

### 2. The Fan Marketplace (pcc-marketplace)
- **Asset Listings**: Grids of redeemable items, exclusive fan experiences, or digital collectibles (NFTs).
- **Redemption Flow**: One-click redemption mechanics triggering background on-chain transfers from the user's Circle-controlled wallet to the merchant/admin wallet.
- **Hero Sections**: Large, engaging banners (`theirs_hero.jsx`) and gamified modules (`theirs_games.jsx`) to drive engagement.

### 3. The Admin Panel (pcc-admin)
- **Overview Dashboard**: Aggregated metrics of total PCC minted, total EUR volume processed via Stripe, and active user wallet count.
- **Infrastructure Management**: Visibility into the `ADMIN_WALLET_ID`, `PCC_CONTRACT_ADDRESS`, and current MATIC gas balances on the Polygon Amoy testnet.
- **Transaction Ledger**: A searchable, filterable table of all on-chain transactions, mapped to their respective Stripe payment intents.

## Responsive Behavior
All interfaces are built using mobile-first principles (e.g., utilizing TailwindCSS utility classes) to ensure 100% functionality on mobile devices, which account for the majority of fan token interactions.
