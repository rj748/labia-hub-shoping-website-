# LibasHub — Premium Clothing Store

A responsive clothing storefront and admin demo built with React/Vite, Tailwind CSS, React Router, Framer Motion, GSAP + ScrollTrigger, Lenis, Lucide React, and localStorage persistence.

## Run locally

```bash
npm install
npm run dev
```

The Vite server binds to `0.0.0.0:5173` for the live preview.

## Storefront

- 24 seeded clothing products across Men, Women, Kids, Eastern and Western; three boutique storefronts use fashion photography.
- Seasonal collections: `/collections/eid`, `/collections/summer`, `/collections/winter`, `/collections/new`, `/collections/bestsellers`, `/collections/sale`.
- Product size/color selection, size guide, AI size recommendation demo, quick-view, wishlist/compare/recently viewed, fit reviews and product Q&A.
- Cart drawer, bundle discount demo, coupon checkout, guest checkout, customer accounts, loyalty points, referral code, saved addresses, size profile, order tracking and return requests.
- Digital gift cards at `/gift-cards`; help chat and WhatsApp entry points.

## Owner admin

- Secret routes: `/admin`, `/admin/1122`, `/admin/333`.
- Use the admin dashboard for catalog, orders/returns, boutiques, coupons, seasonal banners, testimonials, reviews, payments/shipping, WhatsApp, reports and settings.
- Products → Add product supports image URLs, fabric, fit, sizes/colors, stock, prices, WhatsApp overrides and publishing.
- Store Preview has Mobile (360px), Tablet (768px) and Desktop frames.
- Demo data is reset from Store settings. State is saved to browser localStorage.

## Motion

The storefront includes Lenis smooth scrolling, Framer Motion route/modal/toast transitions, GSAP ScrollTrigger reveals and hero parallax, an embroidered geometric SVG motif, subtle grain, glassmorphism, gold/rose-gold foil details, floating product bubbles, pointer-follow 3D product-card tilt, an animated announcement marquee, cart drawer, signature preloader and reading-progress bar. Motion is reduced when `prefers-reduced-motion` is set. The hero image shifts left of its copy on desktop and the signature scales down at tablet/mobile breakpoints.

Payments, customer authentication, chat, referrals and Google login are demo/mock flows; no payment is captured and there is no production backend.

### Founder signature
The animated gold founder signature is enabled by default as **Moiz Rajpoot**. It appears in the storefront header, centered below the footer copyright, the About page, the Admin Overview, the preloader, and on printed order invoices. To edit the name or disable it, sign in to Admin → Store settings → Founder signature, then save. You can upload a custom SVG (up to 100 KB) or revert to the built-in signature. The default signature draws in with a gold flourish and a hover shimmer; print styling isolates the invoice for paper or PDF printing.

## Owner access & demo notes

- Admin entry points: `/admin`, `/admin/1122`, `/admin/333`; demo passwords are `admin`, `1122`, and `333`. Google sign-in is mocked and accepts any Gmail address.
- Add products and toggle their Limited Edition badge in Admin → Products. Custom signatures, store identity, contact details, and WhatsApp settings are managed under Store settings / WhatsApp settings.
- Admin coupons support optional expiry dates; expired or inactive codes are rejected at checkout.
- Customer/admin sessions, product catalog, orders, and settings are local demo state in the browser. Do not use real customer passwords or treat mock checkout as a live payment gateway.
