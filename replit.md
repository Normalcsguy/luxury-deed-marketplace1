# LuxeEstates — Indian Luxury Real Estate Marketplace

## Overview

Full-stack luxury real estate marketplace for India's finest properties — covering Mumbai, Bengaluru, Goa, Punjab, Delhi, Jaipur, Chennai, Hyderabad, Visakhapatnam, and Vijayawada. All 23 listings are priced in ₹. Features Cirrus Wallet integration, smart contract-based property purchases, blockchain deed tokenization, and a Digital Deeds dashboard.

## Property Images

All property images are AI-generated Indian property photos stored in `artifacts/luxe-estates/public/images/properties/`:
- `india-apartment-1.png` — Classic Mumbai housing society exterior
- `india-apartment-2.png` — Modern IT corridor gated complex (Hyderabad/Bengaluru style)
- `india-house-1.png` — South Indian terracotta-roof independent house
- `india-house-2.png` — North Indian double-storey colony house (Delhi style)
- `india-goa-villa.png` — Portuguese colonial heritage villa (Goa)
- `india-land-1.png` — Punjab agricultural farmland with irrigation channels
- `india-land-plot.png` — Rajasthan/North Indian residential vacant plot
- `india-coastal-apartment.png` — Coastal high-rise with Bay of Bengal views (Vizag)
- `india-hero-bg.png` — Homepage hero: Indian luxury township panoramic at golden hour

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React 18 + Vite + Tailwind CSS v4 + Framer Motion
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Design System

- **Background**: Midnight Navy `#0F172A`
- **Accent**: Champagne Gold `#D4AF37`
- **Headings**: Playfair Display (Google Fonts)
- **Body**: Inter (Google Fonts)
- **Layout**: Bento Box grid
- **Nav**: Glassmorphism

## Key Files

### Frontend (artifacts/luxe-estates)
- `src/App.tsx` — Router with all pages
- `src/components/Navbar.tsx` — Glassmorphism nav + Cirrus Wallet button
- `src/components/Hero.tsx` — Cinematic hero with search
- `src/components/PropertyCard.tsx` — Bento card with blockchain badge
- `src/components/PropertyGrid.tsx` — Bento Box grid
- `src/components/BlockchainBadge.tsx` — "Verified on Chain" badge
- `src/contexts/WalletContext.tsx` — Cirrus Wallet React context
- `src/services/WalletService.ts` — Wallet localStorage persistence
- `src/pages/Home.tsx` — Hero + Featured bento grid + Market stats
- `src/pages/Properties.tsx` — Full listings with filters
- `src/pages/PropertyDetail.tsx` — Detail + Smart Contract purchase modal
- `src/pages/Dashboard.tsx` — Digital Deeds portfolio
- `src/pages/About.tsx` — Brand story + Cirrus Protocol explanation
- `src/index.css` — Theme tokens (Midnight Navy + Champagne Gold)

### Backend (artifacts/api-server)
- `src/routes/properties.ts` — Property CRUD + stats + featured
- `src/routes/deeds.ts` — Blockchain deed CRUD
- `src/routes/wallet.ts` — Wallet connect + transaction simulation

### Database (lib/db)
- `src/schema/properties.ts` — Properties table
- `src/schema/deeds.ts` — Blockchain deeds table

## Key Commands

- `pnpm run typecheck` — full typecheck
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks
- `pnpm --filter @workspace/db run push` — push DB schema changes
- `pnpm --filter @workspace/api-server run dev` — run API server
- `pnpm --filter @workspace/luxe-estates run dev` — run frontend

## Blockchain Architecture

The Cirrus Protocol integration simulates:
1. Wallet connection (POST /api/wallet/connect)
2. Smart contract transaction (POST /api/wallet/transaction)
3. NFT deed minting (POST /api/deeds)
4. Deed portfolio view (GET /api/deeds?walletAddress=)

See `README.md` for the full Solidity contract architecture and blockchain flow.

## Data

8 real Miami luxury properties seeded:
- 26 Star Island Dr ($35M) — Star Island waterfront estate
- 9705 Collins Ave PH-4801 ($22.5M) — Oceana Bal Harbour penthouse
- 4779 N Bay Rd ($19.9M) — North Bay Road bayfront compound
- 7881 Fisher Island Dr ($14.75M) — Fisher Island oceanfront residence
- 10203 Collins Ave #4201 ($8.95M) — Porsche Design Tower with Dezervator
- 17901 Collins Ave #4901 ($6.2M) — Regalia full-floor residence
- 3 Indian Creek Dr ($28M) — Indian Creek "Billionaire's Bunker"
- 5201 Pine Tree Dr ($5.5M) — Mid-century Pine Tree Drive estate
