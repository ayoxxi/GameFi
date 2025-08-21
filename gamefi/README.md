# Virtual Asset Marketplace

A comprehensive smart contract for trading virtual gaming assets, NFTs, and digital items on the Stacks blockchain.

## Features

### Core Functionality
- **Asset Minting**: Create virtual assets with metadata, rarity levels, and game origins
- **Marketplace Trading**: List assets for fixed-price sales with customizable durations
- **Auction System**: Create time-based auctions with reserve prices and automatic extensions
- **Offer System**: Make and accept private offers on assets
- **Asset Collections**: Group related assets into verified collections

### User Management
- **User Profiles**: Track reputation, trading history, and verification status
- **Watchlists**: Monitor favorite assets, collections, and traders
- **Reputation System**: Build trust through successful transactions

### Advanced Features
- **Category System**: Organize assets by type with custom commission rates
- **Asset History**: Complete ownership and transfer tracking
- **Fee Management**: Configurable marketplace fees (default 2.5%)
- **Asset Locking**: Temporary locks during auctions and transfers

## Quick Start

### Deploy the Contract
```bash
clarinet deploy
```

### Basic Usage

1. **Create Asset Category** (Admin only):
```clarity
(create-asset-category u1 "Gaming Items" "Virtual weapons and armor" u500 false u1000 u1000000)
```

2. **Mint Virtual Asset**:
```clarity
(mint-virtual-asset "Legendary Sword" "A powerful enchanted blade" u1 "legendary" "{\"damage\": 100, \"enchantment\": \"fire\"}" "RPG Game")
```

3. **List for Sale**:
```clarity
(list-asset-for-sale u1 u50000 u1008)  ;; List asset #1 for 50,000 STX for 7 days
```

4. **Buy Asset**:
```clarity
(buy-asset u1)
```

## Key Functions

| Function | Description |
|----------|-------------|
| `mint-virtual-asset` | Create new virtual assets |
| `list-asset-for-sale` | List assets on marketplace |
| `buy-asset` | Purchase listed assets |
| `create-auction` | Start auction for asset |
| `place-bid` | Bid on active auctions |
| `make-offer` | Make private offers |
| `accept-offer` | Accept incoming offers |

## Asset Categories

Assets are organized into categories with configurable:
- Commission rates for creators
- Price ranges (min/max)
- Verification requirements
- Custom metadata

## Fees

- **Marketplace Fee**: 2.5% (configurable by admin)
- **Creator Royalties**: Set per category
- **Transaction Costs**: Standard STX transfer fees

## Security Features

- Owner-only admin functions
- Asset locking during auctions
- Escrow system for offers and bids
- Verification system for users and assets

## Read-Only Functions

Query contract state without fees:
- `get-asset`: Asset details
- `get-user-profile`: User statistics
- `get-auction`: Auction information
- `get-marketplace-listing`: Current listings

## Development

Built for Stacks blockchain using Clarity smart contract language. Supports comprehensive virtual asset trading with advanced features for gaming and NFT marketplaces.
