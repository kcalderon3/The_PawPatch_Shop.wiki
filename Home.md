Welcome to the The_PawPatch_Shop wiki!

# The Paw Patch Project Wiki

The Paw Patch is a custom pet portrait embroidery storefront for selling sweaters, hoodies, sweatsuit sets, add-ons, and gift cards. The frontend is built with React, Vite, React Router, and plain CSS. The backend plan and scaffold use Vercel API routes, Supabase, Stripe Checkout, and an admin dashboard.

## Current Status

The project currently includes:

- Routed React storefront
- Home, Shop, Gallery, FAQ, Product Order, Checkout Success/Cancel, and Admin routes
- Product cards that open individual order pages
- Cart drawer with quantity editing and subtotal
- Pet photo upload validation for customizable products
- Newsletter footer with social links
- Supabase/Stripe/Vercel backend scaffold
- Admin dashboard scaffold at `/admin`
- Supabase schema migration
- Mock/fallback behavior when backend env vars are not configured

## Tech Stack

- React 19
- React Router
- Vite 7
- pnpm
- Plain CSS
- Vercel hosting and API routes
- Supabase Postgres
- Supabase Storage
- Supabase Auth
- Stripe Checkout
- Optional Resend admin notifications

## Repository Structure

```text
src/App.jsx                         Main app, routes, cart, checkout, admin UI
src/main.jsx                        React mount + BrowserRouter
src/styles.css                      Full visual system and responsive CSS
src/data/storefront.js              Fallback product, gallery, and FAQ data
src/lib/api.js                      Frontend API helpers
api/                                Vercel serverless API routes
api/_lib/                           Shared backend helpers
supabase/migrations/                Supabase database schema
public/assets/                      Product, gallery, hero, footer assets
vercel.json                         Vercel route configuration
.env.example                        Required environment variable template