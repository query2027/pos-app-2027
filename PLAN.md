# pOS screen polish plan

1. ✅ Crawl every screen for owner, tenant, staff and signed-out views on 9 device sizes, light and dark, with contact sheets.
2. ✅ Import the uploaded source into the project root.
3. ✅ Add the missing `.date-pill` styles (formatted label visible, native date input invisible on top).
4. ✅ Align the Join screen columns on screens ≥768px.
5. ✅ Neutral "Invite link" heading when an invite is invalid.
6. ✅ 280px fixes: composer box shrinks, Units actions stack under the name, tab labels hidden below 320px.
7. ✅ Owner Settings phone formatted with `phoneLabel`.
8. ✅ Reports chart: tap or drag anywhere on the plot picks a month; bars now sit on the ₹0 baseline.
9. ✅ Re-crawl (1,368 captures incl. sheets, search, shortcuts, tour, expired/used/locked invites, onboarding): no script errors, no horizontal overflow.
10. ⬜ Small follow-ups: staff/tenant Settings phone still shows "98450 12345" without +91; phone links on Tenant detail are short tap targets at 280px; re-check the Move-out sheet on 280px (crawl click timed out).
11. ⬜ Move the API to Netlify (Functions + Netlify Database, replacing Cloudflare Pages + Supabase). Until then the deployed site serves the app shell and `/api/*` answers 503.
