# Edge Function contract

Deploy Edge Functions with `supabase functions deploy <function-name>`.
Set secrets using `supabase secrets set SUPABASE_URL=... SUPABASE_SERVICE_ROLE_KEY=...`.
Never place the service-role key in Vite variables or frontend code.

Required functions:
- `register-customer`: validate full name/country/PIN; hash PIN server-side using Argon2id or PBKDF2; create Supabase Auth identity/session; create account row; return safe account data.
- `login-customer`: validate account number/PIN, rate-limit failures, verify server-side PIN hash, issue Supabase Auth session.
- `customer-session`: derive account from verified JWT; never accept account ID from browser as authority.
- `customer-history`: return only transactions involving authenticated account.
- `internal-transfer`: verify JWT, active status and PIN; validate recipient and amount; call `post_internal_transfer`; enforce idempotency and audit.

This starter deliberately does not include a shortcut PIN verifier or hard-coded credentials.
External deposits, cash withdrawals, FX conversion, identity checks, payment instructions and owner funding must be implemented only with verified providers, owner authorization, audit trails and independent payment verification. Do not treat uploaded receipts as proof of payment.
