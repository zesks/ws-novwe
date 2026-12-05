# Deployment

## Facts

- Repo: `zesks/ws-novwe` (this repo), branch `main` only — production
  deploys must be based on a commit merged to `main` (EDC constitution
  Art. 5-2).
- Registry entry: `edc-ds1825-site-novwe` (site, DS1825), alias
  `edc-site-novwe`, deploy dir `Apps/site/novwe`, compose project
  `edc-site-novwe`.
- Container joins the external `edc-app` network (alias
  `edc-site-novwe`); no host ports are published. Nginx Proxy Manager
  forwards `novwe.com` / `www.novwe.com` to `edc-ds1825-site-novwe:80`
  (wildcard DNS already covers the hostnames; no Cloudflare change).

## Deploy

On DS1825:

```sh
cd /volume1/docker/edc/Apps/site/novwe   # first time: git clone git@github.com:zesks/ws-novwe.git .
git pull --ff-only
docker compose up -d --build
docker ps --filter name=edc-ds1825-site-novwe
```

Verify from any container on `edc-app`:
`wget -qO- http://edc-ds1825-site-novwe/` returns the Novwe homepage
(`<title>Novwe — One account. One ledger. Every product.</title>`).

## Rollback

```sh
cd /volume1/docker/edc/Apps/site/novwe
docker compose down            # removes the container; no data volumes exist
```

Then remove the `edc-ds1825-site-novwe` entry from the Devices registry
(`registry/services.yaml` + regenerated `registry/target-names.md`),
run `tools/edc_after_change.sh`, and remove the NPM proxy hosts for
`novwe.com` / `www.novwe.com`.
