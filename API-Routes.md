`GET /api/products`

Returns active products. Falls back to local product data if Supabase is not configured.

`POST /api/uploads/sign`

Creates signed Supabase Storage upload details for pet photos.

Validates:
- image file type
- file size
- generated server-side storage path

`POST /api/checkout/session`

Creates a Stripe Checkout Session after server-side validation.

Validates:
- product exists
- color is allowed
- size is allowed
- quantity is valid
- customizable products include upload metadata
- client prices are ignored

`POST /api/stripe/webhook`

Handles Stripe webhook events.

Currently supports:
- checkout.session.completed
Updates:
- payment status
- Stripe session/payment IDs
- customer email
- shipping address
- subtotal
- tax
- total
- paid timestamp
- admin shipping review note if address is outside continental US policy

`GET /api/admin/orders`

Returns orders for approved admins only.
Requires a Supabase access token.

`PATCH /api/admin/orders`

Updates admin-managed order fields such as fulfillment status and admin notes.

`POST /api/subscribe`

Stores newsletter subscribers.