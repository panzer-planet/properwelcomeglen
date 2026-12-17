# welcomeglen.co.za

Astro site, deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`.

## Develop (Windows, no WSL)

Needs Node 22.23.4 or newer (installed with `winget install OpenJS.NodeJS.LTS`).

```powershell
npm install
npm run dev      # http://localhost:4321
npm run build    # output in dist/
```

CI builds with Node 26 (set in the workflow). Keep it in step with your local Node.

## Going live: DNS (not done yet)

`welcomeglen.co.za` still points at the old host (`129.232.213.250`). To switch to GitHub Pages:

1. **Pages must be available for this repo.** On a free GitHub plan Pages only works for **public** repos.
   Either make the repo public (`gh repo edit --visibility public --accept-visibility-change-consequences`)
   or upgrade to GitHub Pro.
2. **Re-enable Pages from Actions with the custom domain** (if it was switched off):
   ```powershell
   gh api -X POST repos/panzer-planet/properwelcomeglen/pages -f build_type=workflow
   gh api -X PUT  repos/panzer-planet/properwelcomeglen/pages -f cname=welcomeglen.co.za
   gh workflow run deploy.yml
   ```
3. **At the DNS provider**, replace the apex `A` record (`129.232.213.250`) with GitHub's four:
   ```
   welcomeglen.co.za      A      185.199.108.153
   welcomeglen.co.za      A      185.199.109.153
   welcomeglen.co.za      A      185.199.110.153
   welcomeglen.co.za      A      185.199.111.153
   www.welcomeglen.co.za  CNAME  panzer-planet.github.io
   ```
   Optional IPv6 (`AAAA`): `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.
   Leave MX/TXT (email) records alone.
4. **Check it**: `Resolve-DnsName welcomeglen.co.za` should show the 185.199.x.153 addresses.
   Propagation can take up to a few hours.
5. **Turn on HTTPS**: repo Settings → Pages → tick "Enforce HTTPS" once the certificate is issued.
6. Recommended: verify the domain under your GitHub account (Settings → Pages → Add a domain).
   This stops anyone else from claiming it for their own Pages site.

`public/CNAME` already holds the domain, so every deploy keeps it.
