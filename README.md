# Numan Razzaq: portfolio

Personal portfolio of **Numan Razzaq**, Software Engineer (React, TypeScript, Next.js, NestJS).

- **Next.js 16** (App Router, static export) + **React 19** + **Tailwind CSS 4**
- Dark/light theme, scroll-driven reveals in pure CSS, reduced-motion aware
- SEO: metadata, Open Graph image generated at build, JSON-LD `Person`, sitemap, robots
- Plain static files, so it runs on Cloudflare Pages or on any server behind Caddy

## Editing content

All content lives in [`lib/data.ts`](lib/data.ts): bio, stats, experience, projects
and skills. The Resume button downloads `public/Numan_Razzaq_Resume.pdf`; replace that
file to update it.

## Optional setup

In `lib/data.ts`, under `site`:

- `booking`: your Calendly link (e.g. `https://calendly.com/<you>/intro-call`). Every
  "Book a free call" button uses it; while empty they open WhatsApp instead.
- `umamiWebsiteId`: the Website ID from cloud.umami.is to turn on cookie-free analytics.

## Structure

```
app/                     routes: home page, /work/[slug] case studies, SEO files
components/
  sections/              one file per home-page section (hero, work, services, …)
  layout/                nav, footer and the floating buttons
  ui/                    small shared pieces: Section, buttons/links, lists, accordion, icons
  effects/               visual effects: pointer background, card glow, typewriter
lib/
  data.ts                all site content
  links.ts               WhatsApp and booking links
  utils.ts               cn() class-name helper
deploy/                  Docker Compose, Caddy config and deploy guide for EC2
```

## Develop

```bash
npm install
npm run dev        # http://localhost:3000
npm run lint && npm run typecheck && npm run build   # static site in out/
```

## Deploy

Pick one:

- **Cloudflare Pages** (free, deploys on every push): [`deploy/cloudflare-pages.md`](deploy/cloudflare-pages.md)
- **Its own EC2 server** (Docker + Caddy): [`deploy/README.md`](deploy/README.md)
