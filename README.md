# Under the Tree

## Setup (fresh Supabase project)
1. Create a project at https://supabase.com/dashboard. In SQL Editor, run the entire schema.sql once. Do not run it on an existing app database.
2. In project settings/API keys, copy the project URL and publishable (or legacy anon) key into config.js. Never use a secret/service-role key.
3. Create a GitHub repository and upload index.html, app.js, config.js and optionally this README. Under Settings > Pages, deploy from the main branch, root folder. Open the published URL.
4. In Supabase Authentication > URL Configuration, set Site URL to the exact published URL and add it to Redirect URLs. Keep email authentication enabled. Supabase's default email service is restricted and rate-limited; configure custom SMTP for family members (Authentication settings) before inviting them. Check your provider's sending limits.
5. Sign in, create a group, copy its invitation code and send it privately. Each family member signs in with their own email and joins using that code and their name.

## Verify before sharing
Use two different accounts in separate browser profiles. Add a gift as A, reserve and purchase it as B, then refresh A's list. A must see neither status nor buyer. B can undo their claim. Try a third account outside the group; it must not see group data. Test simultaneous claims: only one can succeed. Test editing and deleting gifts. Inspect network responses or query claims using A's authenticated session to verify own-gift claims are absent. Never test privacy using the SQL Editor as it runs with elevated privileges.

## Design and limitations
Claims are stored separately and protected by row-level security. A unique primary key prevents duplicate claims. All group members can share the invitation code; no admin or revocation UI yet. Deleting a gift also deletes its claim, without telling the recipient whether it had one. The database project administrator can access all data; the privacy guarantee applies to ordinary app accounts, not project administrators. For a new year, create a new group. Lists refresh when navigating or pressing Refresh; no real-time push. No deployment or live Supabase integration test has been performed. The frontend uses a CDN dependency and requires internet access. Free-tier availability and email limits may change.
