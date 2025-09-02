# Biscayne Capital — Permanent URL & Domain

## Stable URL (Vercel)
1. Push this folder to GitHub.
2. In Vercel: Add New → Project → Import Git Repository → Deploy.
3. You’ll get a stable `https://<project>.vercel.app` URL.

## Custom domain `biscaynecapital.com`
- In Vercel → Settings → Domains → Add `biscaynecapital.com`
- DNS at your registrar:
  - **A** (apex) → `76.76.21.21`
  - **CNAME** `www` → `cname.vercel-dns.com.`
- Vercel will provision SSL automatically once DNS propagates.
