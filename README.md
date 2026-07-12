[README.md](https://github.com/user-attachments/files/29933024/README.md)
# Arkansas High School Championship Almanac

An E4TE Productions public research project for searching and exploring Arkansas high school championship history.

## Technology

Next.js App Router, TypeScript, Tailwind CSS utilities plus a project design layer, PostgreSQL/Prisma deployment schema, and a repeatable workbook-derived public dataset. The current local build uses the verified generated JSON snapshot so it works without database credentials; PostgreSQL becomes the production persistence layer after the owner provisions it and installs Prisma Client.

## Local setup

```bash
cp .env.example .env.local
pnpm install
pnpm dev
```

Open the local URL printed by the development server.

## Environment variables

- `NEXT_PUBLIC_SITE_URL`: canonical production URL.
- `DATABASE_URL`: PostgreSQL connection string.
- `FORMSPREE_ENDPOINT`: private correction-form endpoint.

## Main routes

`/`, `/database`, `/schools`, `/schools/[slug]`, `/sports`, `/sports/[slug]`, `/rankings`, `/about`, and `/corrections`.

## Workbook and annual updates

The source workbook is never overwritten. Audit it first, validate the master table and flagged records, then rebuild the normalized snapshot with:

```bash
python update_almanac.py
```

The production import should checksum the workbook, reject duplicate imports, load schools/sports/championships in a transaction, and save the import report. See `docs/annual-update-process.md` and `docs/data-quality-report.md`.

## Database

Provision PostgreSQL, set `DATABASE_URL`, install Prisma packages, then run:

```bash
pnpm add @prisma/client
pnpm add -D prisma
pnpm prisma generate
pnpm prisma migrate deploy
```

The schema and initial SQL migration are under `prisma/`.

## Validation

```bash
pnpm run lint
pnpm run build
pnpm test
```

Tests cover required public fields, slug normalization, duplicate detection, championship-total reconciliation, competition ranking, combined filters, and URL parameter handling.

## Vercel deployment

1. Push the repository to a Git provider.
2. Import it into Vercel as a Next.js project.
3. Add the three environment variables.
4. Provision PostgreSQL and run `pnpm prisma migrate deploy` against production.
5. Set the build command to `pnpm run build` and deploy.
6. Verify the preview deployment before promoting it.
7. Add the custom domain in Vercel, update DNS, change `NEXT_PUBLIC_SITE_URL`, and redeploy.

Deployment is not complete until the live Vercel URL, database queries, correction form, sitemap, metadata, and generated pages are verified.

## Owner editing

Brand name and footer links live in `config/site.ts`. About copy is in `app/about/page.tsx`. Colors and layout styles are in `app/globals.css`. Replace placeholder E4TE links and artwork before launch. See `docs/owner-editing-guide.md` and `docs/prelaunch-checklist.md`.

## Known limitations

City metadata is incomplete, so city rankings are withheld. Some historical school profiles lack geographic or status fields. Flagged and duplicate-review records remain documented rather than silently corrected. The correction form requires a configured provider endpoint.
