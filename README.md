# Boyfriend Shop — Cloudflare edition

Italian setup guide. Use Cloudflare Workers Free and D1 Free; do not activate paid plans. Quotas apply. No external domain needed.

1. Create a private GitHub repository and upload the extracted project files, preserving the public directory. Never upload passwords.
2. In Cloudflare dashboard, create a D1 database named boyfriend-shop. Copy its database ID into wrangler.jsonc, replacing REPLACE_WITH_D1_DATABASE_ID. In the D1 console execute schema.sql (all three CREATE TABLE statements).
3. In Workers & Pages, connect the GitHub repository, select the project root and deploy command `npx wrangler deploy`. Alternatively, from a computer use `npm install`, `npx wrangler login`, `npx wrangler deploy`.
4. In the Worker settings, Variables and Secrets, add ADMIN_PASSWORD and PLAYER_PASSWORD as encrypted secrets. Use distinct random passwords of at least 12 characters. Do not send them in chat. CLI alternative: `npx wrangler secret put ADMIN_PASSWORD` and `npx wrangler secret put PLAYER_PASSWORD`.
5. Open the workers.dev address. Test both logins, quest approval, reroll, spin, purchase/refund, and cross-device balance. Do not share the link until tests pass. Safari: Share > Add to Home Screen.

The bonus is released on the first authenticated request after Sunday 21:00 Europe/Rome. No sound. Notifications are in-app only. No paid services configured. The app uses a single versioned D1 state row, suitable for a small two-person game, not indefinite large-scale storage (D1 row size limit applies). Export data periodically. No live Cloudflare deployment or end-to-end security test has been performed. GitHub upload from iPhone may require desktop site mode or a computer for directory uploads. 
