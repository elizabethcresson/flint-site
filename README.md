# Flint landing page

Static marketing site for Flint. Plain HTML, no build step.

- `index.html`: the page. It holds the desktop layout (above 820px wide) and the phone layout (820px and below), and scales each to fit the screen.
- `assets/`: images and the logo.

## Launch list form

Both email forms post to the `launch_list` table in the Flint Supabase project using the public anon key, the same table the web app writes to. Rows get `source = 'website'`, or the value of `?ref=` / `?utm_source=` in the URL. A repeat email shows "You're already on the list."

## Links

Sign in, Terms, Privacy and DMCA point to `https://shopflint.app/auth`, `/terms`, `/privacy` and `/dmca` on the web app. If the web app moves, find and replace `https://shopflint.app` in `index.html`.

## Deploy

Any static host works. With Vercel, Netlify or Cloudflare Pages:

1. Import this repository.
2. Framework preset: none / "Other". Build command: none. Output directory: the repository root.
3. Add your domain in the host's domain settings and update DNS as it tells you.
