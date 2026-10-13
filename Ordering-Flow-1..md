1. Customer browses products.
1. Customer opens a product order page.
1. Customer selects color, size, and quantity.
1. Customizable products require a pet photo upload.
1. Frontend requests a signed upload URL from /api/uploads/sign.
1. Browser uploads the photo directly to Supabase Storage.
1. Upload metadata is stored on the cart line item.
1. Customer starts checkout.
1. Frontend calls /api/checkout/session.
1. Backend validates product IDs, prices, sizes, colors, quantities, and uploads.
1. Backend creates a pending Supabase order.
1. Backend creates a Stripe Checkout Session.
1. Stripe collects payment, tax, customer email, and shipping.
1. Stripe webhook updates the Supabase order to paid.
1. Admin reviews and fulfills the order in /admin.