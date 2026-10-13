### Admin route:
`/admin`

The admin dashboard uses Supabase Auth magic links.
### Admin access requires:

`VITE_SUPABASE_URL=`
`VITE_SUPABASE_ANON_KEY=`
`SUPABASE_URL=`
`SUPABASE_SERVICE_ROLE_KEY=`
`ADMIN_EMAILS=`

### Current admin capabilities:
- View orders
- View customer/shipping details
- View order items
- Review upload metadata
- Update fulfillment status
- Save admin notes


### Suggested fulfillment statuses:
- needs_review
- design_sent
- approved
- in_production
- shipped
- cancelled
- refunded

### Deployment
The intended production stack is:
- Vercel for hosting/API routes
- Supabase for database/storage/auth
- Stripe for payment/tax/receipts
- Optional Resend for admin notifications

Deployment steps:
1. Create Supabase project.
2. Run supabase/migrations/001_initial_backend.sql.
3. Confirm the pet-photos bucket exists.
4. Add env vars to Vercel.
5. Add Stripe webhook endpoint:

`https://your-domain.com/api/stripe/webhook`

6. Subscribe webhook to:

`checkout.session.completed`

7. Deploy from GitHub main.