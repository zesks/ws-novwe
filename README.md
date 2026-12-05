# Novwe — public website (novwe.com)

Static single-page site for Novwe, the shared user-centre infrastructure
platform (identity, account centre, operator console, billing ledger,
growth/referrals and the product API).

- One self-contained `index.html` (hash-routed multi-page experience,
  EN default with FR / ZH translations built in).
- Served by nginx (see `Dockerfile` / `nginx.conf`) as container
  `edc-ds1825-site-novwe` on DS1825, behind Nginx Proxy Manager.
- Domains: `novwe.com`, `www.novwe.com`.
- Deployment: see `DEPLOY.md`.
