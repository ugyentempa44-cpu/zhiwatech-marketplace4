# ZhiwaTech Complete Final
Responsive dynamic marketplace matching the supplied reference: hero search, category cards, latest listings, trust strip, mobile navigation and footer. Visitors can read/search only. Active administrators alone can create, upload, edit and delete listings, content, team profiles and media.

## Setup
1. Run `sql/setup_complete_database.sql` in Supabase SQL Editor.
2. Create Auth user with Auto Confirm. Promote: `update public.profiles set role='admin',is_active=true where id=(select id from auth.users where email='YOUR_EMAIL');`
3. Copy `.env.example` to `.env`, add keys, `npm install`, `npm run check`, `npm start`.
4. Render: build `npm install`, start `npm start`, health `/health`; add environment variables and NODE_ENV=production.

## Homepage video slideshow
The headline area is replaced by a black-bordered 16:9 video/image slider. Only administrators can upload or delete slides from Dashboard. Videos autoplay muted and rotate every 8 seconds; images also rotate. Run the updated `sql/setup_complete_database.sql` to create `hero_slides`.

## Header logo
The uploaded ZhiwaTech logo replaces the text brand in the top-left navigation. The optimized transparent asset is `public/images/zhiwatech-logo.png`.
