# Deploying the portfolio on Cloudflare Pages

Free, no server, and every push to `master` goes live by itself.

## 1. Create the project (about 5 minutes)

1. Sign in at <https://dash.cloudflare.com> and open **Workers & Pages**.
2. Click **Create application**, then the link at the bottom of the page to continue to **Pages**.
3. Choose **Import an existing Git repository**, connect GitHub, and give access to **Portfolio** only.
4. Pick the repo and click **Begin setup**. Name the project `numan-razzaq`; the name becomes
   the address, `numan-razzaq.pages.dev` if it's free.
5. Fill in the build settings:

| Setting | Value |
|---|---|
| Production branch | `master` |
| Framework preset | **Next.js (Static HTML Export)** |
| Build command | `npm run build` |
| Build output directory | `out` |
| Environment variable | `NEXT_PUBLIC_SITE_URL` = `https://numan-razzaq.pages.dev` (your address, no slash at the end) |
| Environment variable | `NODE_VERSION` = `22` |

6. Click **Save and Deploy**. **The site is public as soon as this finishes.**

If Cloudflare gives a different `.pages.dev` address, correct `NEXT_PUBLIC_SITE_URL` under
**Settings → Variables and Secrets**, then retry the deployment. The share image, sitemap and
canonical links are built from it.

## 2. Check it

- Home page, `/work/shortlist/`, and any made-up address (it should show the 404 page)
- The Resume button downloads one page
- `/opengraph-image` opens as a picture

## 3. Your own domain (optional, paid yearly)

1. In the project, open **Custom domains → Set up a custom domain**, enter the domain, **Continue**.
   A domain bought from Cloudflare gets its DNS record automatically.
2. Change `NEXT_PUBLIC_SITE_URL` to `https://your-domain` and redeploy.

## Undo

**Deployments → an earlier one → Rollback**, or delete the project to take the site down.
