# REWEAR — Wear the future. Waste nothing.

A circular fashion storefront built with Next.js 16. Future-facing outerwear, conductive knits and modular accessories made from regenerated fibre — every piece traceable, repairable and designed to return.

**Live site:** https://01fe19bcs117-hwa-hackathon.vercel.app

## Features

- **Collections & catalog**: Outerwear, tops, bottoms and accessories across the Bio-Synth, Circuit Noir and Zero-Form collections, with category filtering, search and sorting
- **Product pages**: Holographic garment art, fibre/material story, estimated CO₂e avoided, features, reviews and related pieces
- **Fibre passport**: Every product carries its material origin and carbon saving, with care/repair/return steps
- **Shopping cart**: Persistent localStorage cart with quantity controls, stock limits and fly-to-cart animation
- **Wishlist**: Heart-toggle on product cards, dedicated wishlist page, move to cart
- **AI Style Match**: Four-question matcher that scores the collection DNA and returns a curated edit you can add to bag in one tap
- **Checkout**: Address form with saved addresses, COD / demo / online payment (Razorpay), order confirmation
- **Orders**: My orders list, order detail with status tracker, guest order lookup, cancel with auto-restock
- **User profile**: Avatar upload/preview/remove, saved addresses, order history
- **Admin dashboard**: Product CRUD with image upload, order management with status updates, support ticket system
- **Support chatbot**: Quick replies, order lookup, cancel/return/refund flows with a confirm step, ticket creation and status polling
- **Gallery & reviews**: Public photo uploads and star-rated customer reviews
- **Newsletter & restock alerts**: Email capture with duplicate detection and back-in-stock notifications
- **Sustainability page**: Traceability, design-for-disassembly and repair-before-replace pillars

## Tech Stack

- **Framework**: Next.js 16 (App Router, React 19, TypeScript)
- **Styling**: Tailwind CSS 4, custom animations
- **3D**: three.js hero scene
- **Storage**: Vercel Blob (products, orders, users, gallery, reviews, newsletter, support tickets)
- **Auth**: HttpOnly cookies (`pb_user`, `pb_admin`) with middleware protection
- **Payments**: Razorpay (demo mode when keys are not configured)
- **Deployment**: Vercel

## Quick Start

```bash
git clone https://github.com/roshanvernekar3/01fe19bcs117-hwa-hackathon.git
cd 01fe19bcs117-hwa-hackathon
npm install

# Configure environment
cp .env.example .env.local
# Add your keys:
# BLOB_READ_WRITE_TOKEN=vercel_blob_token
# BLOB_STORE_ID=vercel_blob_store_id
# ADMIN_PASSWORD=rewear-admin  (default)
# RESEND_API_KEY=optional_for_emails
# RAZORPAY_KEY_ID=optional
# RAZORPAY_KEY_SECRET=optional

npm run dev
# Open http://localhost:3000
```

## Project Structure

```
src/
├── app/
│   ├── page.tsx            # Home (hero, collections, manifesto, trending, sustainability)
│   ├── products/           # Catalog + product detail ([slug])
│   ├── style-match/        # AI Style Match questionnaire
│   ├── sustainability/     # Materials, pillars and care loop
│   ├── cart/ checkout/     # Bag and checkout flow
│   ├── orders/             # My orders, order detail, confirmation
│   ├── profile/ wishlist/  # Account, saved addresses, wishlist
│   ├── support/ legal/     # Support centre and policies
│   ├── admin/              # Admin dashboard (protected)
│   └── api/                # Products, orders, cart, auth, payment, gallery, reviews, support
├── components/
│   ├── home/               # Hero, HeroScene (three.js), Collections, Signal, Trending
│   ├── GarmentArt.tsx      # Holographic garment scans
│   ├── AddToCart.tsx       # Qty stepper, wishlist, fly animation
│   ├── ChatWidget.tsx      # Support chatbot
│   ├── ProductCard.tsx     # Product grid card
│   └── ...                 # Header, Footer, Brand, Reveal, Parallax, etc.
├── lib/
│   ├── products.ts         # Product types + static catalog
│   ├── products-store.ts   # Catalog (Vercel Blob)
│   ├── orders.ts           # Order persistence (Vercel Blob)
│   ├── users.ts            # Accounts (Vercel Blob)
│   ├── addresses.ts        # Saved addresses
│   ├── support.ts          # Support tickets
│   ├── cart-context.tsx    # Cart state (localStorage)
│   ├── wishlist-context.tsx # Wishlist state (localStorage)
│   └── brand.ts            # Nav, stats, pillars, materials
└── middleware.ts           # Admin route protection
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `BLOB_READ_WRITE_TOKEN` | Yes | Vercel Blob RW token |
| `BLOB_STORE_ID` | Yes | Vercel Blob store ID |
| `ADMIN_PASSWORD` | No | Admin cookie secret (default: `rewear-admin`) |
| `ADMIN_EMAILS` | No | Comma-separated admin emails |
| `RESEND_API_KEY` | No | Restock / notification emails |
| `RESEND_FROM` | No | Sender address for emails |
| `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` | No | Razorpay payments |
| `NEXT_PUBLIC_RAZORPAY_KEY_ID` | No | Razorpay checkout key (client) |
| `NEXT_PUBLIC_SITE_URL` | No | Canonical site URL |

## Admin Access

1. Go to `/admin/login`
2. Enter the password from `ADMIN_PASSWORD` (default: `rewear-admin`)
3. Manage Products, Orders and Support

## Development Commands

```bash
npm run dev      # Start dev server (Turbopack)
npm run build    # Production build
npm run start    # Start production server
npm run lint     # ESLint check
npx tsc --noEmit # TypeScript check
```

## Deployment

Connected to Vercel project `01fe19bcs117-hwa-hackathon`. Push to `main` auto-deploys:

```bash
git push origin main
# Or manual: vercel --prod
```

Live at: **https://01fe19bcs117-hwa-hackathon.vercel.app**

## Security Notes

- `.env.local` is gitignored — never commit secrets
- Admin routes protected by middleware (cookie check)
- HttpOnly cookies for auth tokens
- Razorpay keys only used server-side
- Vercel Blob tokens never exposed to the client

## License

MIT
