### products
Stores storefront product information.
Important fields:
- id
- name
- base_price
- category
- images
- description
- customizable
- active
- sort_order

### product_options
Stores available colors and sizes per product.
orders
Stores order-level data.
Important fields:
- status
- fulfillment_status
- stripe_session_id
- stripe_payment_intent_id
- customer email/name
- shipping address
- subtotal/tax/total cents
- admin notes
- paid timestamp

### order_items
Stores product snapshots for each order.

### order_item_uploads
Stores uploaded pet photo metadata and Supabase Storage paths.

### subscribers
Stores newsletter emails.