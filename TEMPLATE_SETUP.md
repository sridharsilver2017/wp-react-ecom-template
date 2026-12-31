# Reusable WordPress + React E-commerce Starter Template

Use this template repository to launch new headless WooCommerce + React (Vite) storefronts while keeping all core e-commerce features intact.

## What Works Out of the Box
- **WooCommerce Store API + Custom Core Plugin** (`src/api/client.ts` & `backend/wp-content/plugins/mediherbz-core/`)
- **SWR Fast Caching** (`0ms` instant load + 15s background revalidation)
- **Direct UPI Checkout Modal** (Dynamic QR, App Deep Link, 12-Digit UTR validation, duplicate UTR protection, Payment Proof screenshot + WhatsApp share)
- **Cart, Wishlist, Coupons, Order Tracking, Account, Live WP Policy Pages**
- **Admin Dashboard (`/admin`)** to manage UPI ID, Payee Name, Phone, Email, Address, Announcement Bar, Brand Colors

## 5-Step Setup for a New Storefront
1. **Create a new repository** from this template on GitHub (`Use this template`).
2. **Backend Setup:** Install WordPress + WooCommerce on your hosting/Pantheon, activate `backend/wp-content/plugins/mediherbz-core`, and import your products & policy pages (`shipping-policy`, `refund-and-returns-policy`, `privacy-policy-2`, `terms-conditions`).
3. **Connect API:** Copy `frontend/.env.example` to `frontend/.env` (or set `VITE_WP_API_URL` in Cloudflare Pages Environment Variables) to point to your new WordPress URL.
4. **Customize Design & Branding:**
   - Replace logo/favicon in `frontend/public/brand/`
   - Update theme colors & fonts in `frontend/src/index.css` (`@theme`)
   - Customize `Header.tsx`, `Footer.tsx`, `HomePage.tsx`, `HeroSlider.tsx`, and `AboutPage.tsx` for your new brand.
5. **Deploy:** Connect the new GitHub repo to **Cloudflare Pages** (build command: `cd frontend && npm install && npm run build`, output directory: `frontend/dist`), then open `/admin` to save your new **UPI ID**, **Phone**, **Email**, and **Address**.
