# B2B Payment Gateway

The PaieCash.coin infrastructure extends beyond consumer applications to provide a robust B2B Payment Gateway, enabling merchants, creators, and third-party applications to integrate and accept PCC tokens and EUR settlements.

## Admin Architecture

The core of the B2B functionality revolves around the `pcc-admin` dashboard and the central `ADMIN_WALLET_ID`. 

### Developer-Controlled Wallets
Unlike traditional non-custodial systems requiring merchants to manage private keys, the platform leverages Circle's Developer-Controlled Wallets. The `setup-pcc.js` script provisions an enterprise-grade Admin Wallet on the Polygon Amoy testnet. This wallet acts as the central treasury and clearinghouse for all B2B transactions.

## Merchant Onboarding and Wallet Sets

1. **Wallet Generation**: When a new B2B merchant is onboarded, they are assigned a unique wallet within the master `WALLET_SET_ID`.
2. **Gas Station Abstraction**: The platform automatically handles MATIC gas fees for merchant transactions, utilizing a sponsored gas model so merchants never need to hold native network tokens.
3. **Treasury Management**: Merchants can view aggregated token inflows via the `pcc-admin` interface, mapping on-chain transaction hashes directly to the products or services rendered.

## Integration Methods

Third-party platforms can integrate the B2B Payment Gateway through two primary methods:

1. **Direct API Integration**: Utilizing the Node.js backend to generate payment intents and monitor the Stripe webhook (`/webhook`) for fiat settlements.
2. **On-Chain Listener**: Subscribing to events emitted by the `PCC_CONTRACT_ADDRESS` on Polygon, automatically executing local business logic when tokens are transferred to their designated merchant address.

## Settlement and Payouts

Currently, the system processes incoming EUR via Stripe and immediately mints the equivalent PCC to the user, who then transfers it to the merchant. Future upgrades will include automated outbound fiat payouts, converting accumulated merchant PCC back to EUR via Circle's robust redemption API and Stripe Connect.
