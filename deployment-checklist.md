# Deployment Checklist

- Configure `NEXT_PUBLIC_SITE_URL`, `DATABASE_URL`, and `FORMSPREE_ENDPOINT` in Vercel.
- Provision PostgreSQL and apply production migrations.
- Run validation-only workbook import and review all warnings.
- Run typecheck, lint, tests, and production build.
- Verify homepage totals, database combinations, pagination, generated school/sport pages, rankings, correction form, sitemap, robots, canonical URLs, and social previews.
- Replace placeholder E4TE links and branding assets.
- Set the custom domain in Vercel and update DNS.
- Update `NEXT_PUBLIC_SITE_URL`, redeploy, and verify canonical metadata.
- Confirm no audit-only fields or correction contact information are public.
