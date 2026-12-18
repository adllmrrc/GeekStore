<div align="center">

<img src="https://raw.githubusercontent.com/adllmrrc/adllmrrc/main/assets/feature-geekstore.svg" width="100%" alt="GeekStore — Retro gaming storefront with Stripe checkout"/>

# GeekStore

**A production-grade retro gaming storefront with unified product state, cart, wishlist, Stripe Checkout, order confirmation emails, and payment recovery flows.**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-geek--store--olive.vercel.app-fbbf24?style=for-the-badge&logo=vercel)](https://geek-store-olive.vercel.app/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Stripe](https://img.shields.io/badge/Stripe-Checkout_%2B_Webhooks-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)
[![License](https://img.shields.io/badge/License-MIT-fbbf24?style=for-the-badge)](LICENSE)

</div>

---

## 🎯 Overview

GeekStore is a **clean, focused e-commerce experience** for retro gaming enthusiasts. Instead of drowning users in hundreds of low-signal products, the store curates a tight lineup of handhelds, mini arcade cabinets, controllers, and collectibles — each presented with rich detail, real reviews, and a checkout flow that just works.

### Design Philosophy

- **Signal over Noise** — Curated catalog, not a marketplace dump
- **Unified State** — One data model powers products, cart, wishlist, and checkout
- **Trust First** — Real reviews, transparent pricing, 30-day returns, free shipping
- **Recovery Ready** — Cancelled payments don't lose the cart; recovery page included

---

## ✨ Features

### 🛍️ Product Discovery
- **Curated Lineup** — Handhelds, mini cabinets, controllers, keychains
- **Rich Product Pages** — Specs, gallery, reviews, related products, quick-add
- **Shared State Layer** — Products, cart, wishlist, reviews sync across all pages
- **Search & Filter** — By platform, price, rating, availability

### 🛒 Cart & Wishlist
- **Persistent Cart** — localStorage survives browser restarts
- **Wishlist** — Save for later, shareable links, move to cart in one click
- **Quantity Management** — Inline updates, stock validation, max limits
- **Mini Cart** — Slide-over panel accessible from any page

### 💳 Stripe Checkout
- **Stripe Checkout Sessions** — Secure, PCI-compliant, hosted payment page
- **Line Items from Shared State** — No price tampering; server validates
- **Webhook Handling** — `checkout.session.completed` → order creation + email
- **Metadata** — Cart ID, customer email, shipping info passed through

### 📧 Email & Recovery
- **Order Confirmation** — HTML email with items, totals, tracking placeholder
- **Payment Cancelled Recovery** — `/cancel.html` preserves cart, offers retry
- **Contact Form** — Nodemailer → Gmail SMTP (or any SMTP)
- **Webhook Idempotency** — Stripe signature verification + idempotency keys

### 🎨 Presentation
- **Design System** — CSS variables, fluid spacing, consistent radius/typography
- **Trust Signals** — Rating aggregates, review counts, shipping/returns badges
- **Responsive** — Mobile-first, touch-friendly, 44px+ tap targets
- **Performance** — No framework runtime, minimal JS, optimized images (AVIF/WebP)

---

## 🖥️ Screenshots

<div align="center">

| Homepage | Product Page | Cart & Checkout |
|:---:|:---:|:---:|
| ![Homepage](assets/screenshots/geekstore-desktop-light-home.webp) | ![Product](assets/screenshots/geekstore-desktop-light-products.webp) | ![Cart](assets/screenshots/geekstore-desktop-light-cart.webp) |

| Wishlist | Success / Cancel | Mobile View |
|:---:|:---:|:---:|
| ![Wishlist](assets/screenshots/geekstore-home-desktop.png) | ![Success](assets/screenshots/geekstore-desktop-light-checkout.webp) | ![Mobile](assets/screenshots/geekstore-mobile-light-home.webp) |

*Real application screenshots captured from [geek-store-olive.vercel.app](https://geek-store-olive.vercel.app/)*

</div>

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Backend** | Node.js + Express.js |
| **Payments** | Stripe (Checkout Sessions, Webhooks, Refunds) |
| **Email** | Nodemailer (SMTP: Gmail, SendGrid, etc.) |
| **Frontend** | Vanilla JS (ES Modules), CSS Variables, HTML5 |
| **State** | Shared `window.GS` state object (products, cart, wishlist) |
| **Images** | AVIF/WebP with `<picture>` fallbacks |
| **Deploy** | Vercel (serverless functions) + Static assets |
| **Config** | `.env` + `prices.csv` for Stripe Price ID sync |

---

## 📁 Project Structure

```
GeekStore/
├── package.json            # express, stripe, cors, dotenv, nodemailer
├── server.js               # Express server (467 lines)
│   # Routes:
│   # GET  /api/products          → product catalog
│   # GET  /api/products/:slug    → single product
│   # POST /api/checkout          → create Stripe Checkout Session
│   # POST /api/webhook           → Stripe webhook handler
│   # POST /api/contact           → contact form → email
│   # GET  /api/health            → health check
├── prices.csv              # Stripe Price ID mapping (slug,priceId)
├── vercel.json             # Vercel config (rewrites, functions)
└── public/
    ├── index.html          # Homepage (hero, featured, testimonials, FAQ)
    ├── products.html       # Product grid (all products)
    ├── product pages:
    │   ├── r36s.html       # R36S Handheld
    │   ├── arcade.html     # Mini Arcade Cabinet
    │   ├── controller.html # Bluetooth Retro Controller
    │   └── keychain.html   # Collectible Keychain
    ├── cart.html           # Cart with quantity, wishlist move, checkout
    ├── wishlist.html       # Saved items
    ├── success.html        # Post-payment success (order summary)
    ├── cancel.html         # Payment cancelled (cart preserved, retry)
    ├── about.html          # Brand story
    ├── contact.html        # Contact form + FAQ
    ├── site.js             # Shared state + UI logic (cart, wishlist, products)
    ├── theme.css           # Design system (variables, components, utilities)
    ├── service-worker.js   # Basic offline caching
    └── assets/
        └── images/         # Product photos (AVIF/WebP/JPG)
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Stripe account (test mode)
- SMTP credentials (Gmail App Password, SendGrid, etc.)

### Local Development

```bash
# Clone
git clone https://github.com/adllmrrc/GeekStore.git
cd GeekStore

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your keys:
# STRIPE_SECRET_KEY=sk_test_...
# STRIPE_WEBHOOK_SECRET=whsec_...
# PUBLIC_BASE_URL=http://localhost:3001
# EMAIL_USER=your@gmail.com
# EMAIL_PASS=app-password
# CONTACT_EMAIL=support@yourdomain.com

# Start dev server
npm start
# → http://localhost:3001
```

### Stripe Setup

1. **Create Products & Prices** in Stripe Dashboard (or use `prices.csv` format)
2. **Add Webhook Endpoint**: `https://your-domain.vercel.app/api/webhook`
   - Events: `checkout.session.completed`, `checkout.session.expired`
3. **Copy Webhook Signing Secret** to `STRIPE_WEBHOOK_SECRET`

### Price Sync (CSV)

```csv
# prices.csv
slug,priceId
r36s,price_1234567890
arcade,price_1234567891
controller,price_1234567892
keychain,price_1234567893
```

Run sync: `node scripts/sync-prices.js` (reads CSV → updates `server.js` product prices)

### Test Checkout

```bash
# Local test
npm run test:stripe

# Against deployed
TEST_BASE_URL=https://geek-store-olive.vercel.app npm run test:stripe
```

---

## 🌐 Deployment (Vercel)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod

# Add Environment Variables in Vercel Dashboard:
# STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, PUBLIC_BASE_URL
# EMAIL_USER, EMAIL_PASS, CONTACT_EMAIL
```

### Vercel Configuration (`vercel.json`)

```json
{
  "functions": { "server.js": { "maxDuration": 30 } },
  "rewrites": [
    { "source": "/api/(.*)", "destination": "/server.js" },
    { "source": "/(.*)", "destination": "/public/$1" }
  ]
}
```

---

## 🧪 Testing Checklist

- [ ] Homepage loads → featured products → click through to product pages
- [ ] Product page: gallery, specs, reviews, quick-add to cart
- [ ] Cart: quantity updates, remove, move to wishlist, subtotal correct
- [ ] Wishlist: add/remove, move to cart, persists across pages
- [ ] Checkout: Stripe session created → redirect → payment → success page
- [ ] Webhook: `checkout.session.completed` → order email sent
- [ ] Cancel flow: payment cancelled → `/cancel.html` → cart intact → retry works
- [ ] Contact form: validation → email sent → toast confirmation
- [ ] Mobile: touch targets, hamburger menu, cart drawer, forms usable
- [ ] Images: AVIF/WebP load, fallbacks work, lazy loading

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built with intention by [Chahine Dahabi](https://github.com/adllmrrc)**

[🌐 Live Demo](https://geek-store-olive.vercel.app/) · [📦 Repository](https://github.com/adllmrrc/GeekStore) · [🐛 Issues](https://github.com/adllmrrc/GeekStore/issues) · [📬 Contact](mailto:Chahine.daha@gmail.com)

</div>