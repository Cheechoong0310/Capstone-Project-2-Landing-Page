# Steermaster Automotive — Landing Page & CMS

Capstone Project 2 · Bachelor of Software Engineering, Year 3

Steermaster Automotive is a customer-facing automotive accessories website with a product catalogue and an internal content management system (CMS). Customers can discover compatible products, browse upgrade collections and submit enquiries; authorised staff can manage catalogue content through the CMS.

## Features

- Product collections, category and tag navigation, search and product detail pages
- Product specifications, fitment information, images and videos
- WhatsApp enquiries, comparison pages, installation guides and blog articles
- Responsive interface, animated product presentations and SEO metadata
- Supabase-backed product catalogue, taxonomy and media management
- Authenticated CMS with administrator-only catalogue updates

## Technology stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, GSAP, Three.js, Supabase (PostgreSQL, Auth and Storage), and optional Cloudflare R2 media uploads.

## Getting started

**Requirements:** Node.js 22 or newer and npm.

```bash
npm install
npm run dev
```

Open [http://localhost:3003](http://localhost:3003). Without database configuration, the site falls back to the sample catalogue in `src/data.ts`. Some dynamic categories may be unavailable in this mode.

### Connect your own database and CMS

1. Create a new Supabase project, separate from the inventory system.
2. Follow [the CMS setup guide](docs/supabase-cms-setup.md) to configure tables, row-level security, storage and an administrator account.
3. Copy `.env.example` to `.env.local`.
4. Configure the following environment variables with your own project values:

| Variable | Purpose |
| --- | --- |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Public catalogue reads |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only administrative operations |
| `STEERMASTER_ADMIN_EMAILS` | Comma-separated administrator email addresses |
| `SUPABASE_PRODUCT_IMAGE_BUCKET` | Product image storage bucket |
| `NEXT_PUBLIC_MEDIA_UPLOAD_WORKER_URL` | Optional media upload worker URL |

5. Restart the development server and open [http://localhost:3003/admin-steermaster](http://localhost:3003/admin-steermaster).

Keep server credentials in local environment variables or the hosting provider's secret settings. Never commit a real `.env.local` file or expose the Supabase service role key to the browser.

## Project structure

```text
src/app/          Next.js pages, routes and CMS
src/components/   Reusable site and product UI
src/content/      Collection, media and review content
src/lib/          Catalogue, authentication and utility logic
src/data.ts       Fallback product catalogue
public/           Static assets
docs/             CMS setup and technical documentation
scripts/          Catalogue migration and image maintenance utilities
```

## Build and deployment

```bash
npm run build
npm run start
```

Deploy using a Next.js-compatible host such as Vercel. Configure the required environment variables for your own deployment.

## Related project

[Steermaster Inventory System](https://github.com/Cheechoong0310/Capstone-Project-2-Inventory-System) — a separate internal application for inventory and business operations.

## Copyright

Published for capstone project review. Public repository visibility does not grant a software or asset reuse licence. Steermaster Automotive retains its rights unless otherwise stated.
