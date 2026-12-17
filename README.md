# White Graphics Portfolio

## Supabase setup already completed
This site is configured to use the Supabase project URL and publishable key supplied by the owner. The browser key is a publishable key; do not replace it with a `service_role` or secret key.

## Deploy to GitHub Pages
1. Extract this ZIP.
2. Open the `white_graphics_portfolio` folder.
3. Upload **all contents inside that folder** to the root of your GitHub Pages repository (keep the `assets` folder, `index.html`, and `config.js` together).
4. Commit the changes and wait for GitHub Pages to publish.
5. Open your website and click **OWNER LOGIN**. Sign in with the owner email and password created in Supabase Authentication → Users.

## Admin features
- Sign in / sign out using Supabase Auth.
- Add projects with a cover image and optional YouTube, Vimeo, or direct MP4 URL.
- Edit and delete projects.
- Project records are stored in `public.portfolio_projects`; images are stored in the `portfolio-media` bucket.

## Security notes
- Supabase Row Level Security policies must restrict insert, update, and delete to the owner UUID, as configured in the SQL setup.
- Public read access is enabled for published portfolio projects and cover images so visitors can see the portfolio.
- Never share or place a Supabase database password, service-role key, or secret key in this website.
- The publishable key in `config.js` is visible to website visitors by design; RLS policies are what protect your data.

## Upload note
The admin form uploads cover images. For video projects, paste a YouTube/Vimeo URL or a direct MP4 URL into the Video URL field.
