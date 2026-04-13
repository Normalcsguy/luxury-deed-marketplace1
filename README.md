# LuxeEstates — Luxury Real Estate Marketplace with Blockchain Deeds

> A professional, high-end real estate marketplace for ultra-luxury Miami properties, where every deed is tokenized on the Cirrus blockchain.

---

## Overview

LuxeEstates is a full-stack real estate marketplace built for discerning buyers of Miami's most exclusive properties. It integrates a Cirrus Wallet connection, smart contract-based property purchase simulation, and an on-chain Digital Deeds dashboard — all presented through a custom boutique UI with a Midnight Navy and Champagne Gold palette.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS v4, Framer Motion |
| Backend | Node.js (Express 5), TypeScript |
| Database | PostgreSQL + Drizzle ORM |
| API Contract | OpenAPI 3.1 → Orval (React Query hooks + Zod schemas) |
| Blockchain (Simulated) | Cirrus Network (EVM-compatible Layer 2) |
| Package Manager | pnpm workspaces (monorepo) |

---

## Folder Structure

```
/
├── artifacts/
│   ├── api-server/               # Express API server
│   │   └── src/
│   │       ├── routes/
│   │       │   ├── properties.ts  # Property CRUD endpoints
│   │       │   ├── deeds.ts       # Blockchain deed endpoints
│   │       │   └── wallet.ts      # Wallet connect & transaction simulation
│   │       └── app.ts
│   └── luxe-estates/             # React frontend (Vite)
│       └── src/
│           ├── components/
│           │   ├── Navbar.tsx          # Glassmorphism nav + Cirrus Wallet button
│           │   ├── Hero.tsx            # Cinematic full-screen hero section
│           │   ├── PropertyCard.tsx    # Bento-style card with blockchain badge
│           │   ├── PropertyGrid.tsx    # Responsive bento box grid layout
│           │   └── BlockchainBadge.tsx # Reusable "Verified on Chain" badge
│           ├── contexts/
│           │   └── WalletContext.tsx   # React context for Cirrus Wallet state
│           ├── services/
│           │   └── WalletService.ts    # Wallet persistence (localStorage)
│           ├── pages/
│           │   ├── Home.tsx            # Hero + Featured Bento Grid + Stats
│           │   ├── Properties.tsx      # Full listings with filter/search
│           │   ├── PropertyDetail.tsx  # Detail view + Smart Contract purchase flow
│           │   ├── Dashboard.tsx       # Digital Deeds portfolio dashboard
│           │   └── About.tsx           # Brand story + Cirrus Protocol explanation
│           └── index.css              # Theme tokens (Midnight Navy + Champagne Gold)
├── lib/
│   ├── api-spec/
│   │   └── openapi.yaml          # Single source of truth for all API contracts
│   ├── api-client-react/         # Generated React Query hooks (via Orval)
│   ├── api-zod/                  # Generated Zod validation schemas
│   └── db/
│       └── src/schema/
│           ├── properties.ts     # Drizzle schema for properties table
│           └── deeds.ts          # Drizzle schema for blockchain deeds table
└── README.md
```

---

## Blockchain Architecture

### Overview

LuxeEstates simulates a complete blockchain-based property transfer system using the **Cirrus Protocol** — a fictional EVM-compatible Layer 2 network optimized for real estate asset tokenization.

In a production deployment, this would be wired to an actual Solidity smart contract. The simulation faithfully mirrors the real transaction flow.

```
Buyer                 LuxeEstates              Cirrus Network
  │                       │                         │
  ├─ Connect Wallet ──────►                         │
  │                       ├─── POST /wallet/connect  │
  │                       ◄─── { address, balance }  │
  │                       │                         │
  ├─ Click "Buy" ─────────►                         │
  │                       │                         │
  ├─ Confirm Transaction ──►                         │
  │                       ├─── POST /wallet/transaction
  │                       │                   ├─── Smart Contract Escrow
  │                       │                   ├─── Atomic Swap (funds ↔ title)
  │                       │                   └─── Deed NFT Minted
  │                       ◄─── { txHash, blockNumber, tokenId }
  │                       │                         │
  │                       ├─── POST /deeds (record on-chain deed)
  │                       ◄─── Deed with property details
  │                       │                         │
  ├─ View Digital Deed ────►                         │
```

### Smart Contract: `LuxeDeedContract`

The simulated Solidity contract would implement the following interface:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

/**
 * @title LuxeDeedContract
 * @notice Manages tokenized real estate deeds on the Cirrus Network
 * @dev Each token represents a Non-Fungible Deed (NFD) for a property
 */
contract LuxeDeedContract is ERC721, Ownable {

    struct PropertyDeed {
        uint256 propertyId;       // LuxeEstates DB property ID
        string  propertyAddress;  // Physical street address
        uint256 purchasePrice;    // In wei (ETH)
        uint256 closingTimestamp; // Block timestamp at transfer
        address seller;           // Previous owner
        address buyer;            // New owner
    }

    mapping(uint256 => PropertyDeed) public deeds;
    uint256 private _nextTokenId;

    event DeedMinted(
        uint256 indexed tokenId,
        address indexed buyer,
        uint256 indexed propertyId,
        uint256 purchasePrice
    );

    constructor() ERC721("LuxeEstate Deed", "LDEED") Ownable(msg.sender) {}

    /**
     * @notice Executes an atomic property transfer
     * @dev Funds are held in escrow by this contract during due diligence.
     *      Upon both party confirmation, the deed transfers atomically.
     * @param buyer         Buyer's wallet address
     * @param propertyId    LuxeEstates internal property identifier
     * @param propertyAddr  Street address of the property
     */
    function mintDeed(
        address buyer,
        uint256 propertyId,
        string calldata propertyAddr
    ) external payable onlyOwner returns (uint256) {
        uint256 tokenId = _nextTokenId++;

        deeds[tokenId] = PropertyDeed({
            propertyId:       propertyId,
            propertyAddress:  propertyAddr,
            purchasePrice:    msg.value,
            closingTimestamp: block.timestamp,
            seller:           owner(),
            buyer:            buyer
        });

        _safeMint(buyer, tokenId);

        emit DeedMinted(tokenId, buyer, propertyId, msg.value);
        return tokenId;
    }

    /**
     * @notice Returns full deed metadata for a given token
     */
    function getDeed(uint256 tokenId) external view returns (PropertyDeed memory) {
        return deeds[tokenId];
    }
}
```

### Cirrus Wallet Integration

The `WalletService` and `WalletContext` modules handle wallet state:

1. **Connect**: `POST /api/wallet/connect` with `{ walletType: "cirrus" }` returns a simulated wallet with address, balance (ETH), and network name.
2. **Persist**: Wallet state is stored in `localStorage` via `WalletService` and rehydrated on page load.
3. **Purchase**: `POST /api/wallet/transaction` simulates the smart contract call — it returns a transaction hash, block number, gas used, contract address, and NFT token ID.
4. **Deed Minting**: After a successful transaction, `POST /api/deeds` records the deed in PostgreSQL, associated with the wallet address and property.
5. **Dashboard**: `GET /api/deeds?walletAddress=0x...` retrieves all deeds for a connected wallet, joined with property data.

### Why Cirrus (Layer 2)?

Traditional Ethereum mainnet transaction fees (gas) can be prohibitive for real-world real estate closings. Cirrus is designed as an EVM-compatible Layer 2 using optimistic rollups, offering:

- **Sub-cent gas fees** — Closing a $30M property deal for less than $0.10 in gas
- **EVM compatibility** — Full Solidity smart contract support
- **Ethereum security inheritance** — Rollup proofs settled on Ethereum L1
- **Instant finality** — Transactions confirmed in seconds, not minutes

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/properties` | List all properties (supports filter params) |
| GET | `/api/properties/featured` | Featured listings for homepage |
| GET | `/api/properties/stats` | Marketplace statistics |
| GET | `/api/properties/:id` | Single property detail |
| GET | `/api/deeds?walletAddress=...` | Wallet's blockchain deeds |
| POST | `/api/deeds` | Mint a new deed after purchase |
| GET | `/api/deeds/:id` | Single deed detail |
| POST | `/api/wallet/connect` | Connect Cirrus Wallet (simulation) |
| POST | `/api/wallet/transaction` | Execute smart contract purchase |

---

## Design System

| Token | Value |
|---|---|
| Primary Background | `#0F172A` — Midnight Navy |
| Accent / Gold | `#D4AF37` — Champagne Gold |
| Heading Font | Playfair Display (Google Fonts) |
| Body Font | Inter (Google Fonts) |
| Layout | Bento Box grid (CSS Grid, `auto-rows`) |
| Navigation Style | Glassmorphism (`backdrop-blur`, semi-transparent) |
| Animation | Framer Motion (scroll-triggered, staggered entrance) |

---

## Running Locally

### Prerequisites

- Node.js 18+
- pnpm (`npm install -g pnpm`)
- PostgreSQL database (or set `DATABASE_URL`)

### Setup

```bash
# Install dependencies
pnpm install

# Push database schema
pnpm --filter @workspace/db run push

# Regenerate API client from OpenAPI spec
pnpm --filter @workspace/api-spec run codegen

# Start API server
pnpm --filter @workspace/api-server run dev

# Start frontend
pnpm --filter @workspace/luxe-estates run dev
```

### Environment Variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `SESSION_SECRET` | Session signing secret |
| `PORT` | Service port (auto-assigned in Replit) |
| `BASE_PATH` | URL base path (auto-assigned in Replit) |

---

## Future Enhancements

- **Real Cirrus Network Integration**: Replace simulation with actual `ethers.js` / `wagmi` wallet connection and on-chain contract calls
- **IPFS Storage**: Store deed metadata and property documents on IPFS, referenced in the NFT's `tokenURI`
- **Fractional Ownership**: Allow multiple buyers to hold fractional deed tokens for a single property
- **Deed Transfer**: Enable peer-to-peer deed transfers between Cirrus wallets
- **KYC/AML Integration**: Gate purchases behind verified identity (Persona, Jumio)
- **Multi-signature Escrow**: Require notary + buyer + seller for atomic swap execution

---

*LuxeEstates — Where Extraordinary Properties Find Extraordinary Owners.*
