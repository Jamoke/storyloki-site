# storyloki.com — parked site

Static holding page for **storyloki.com**, served by GitHub Pages. The
StoryLoki app (Book Friends) was shut down in December 2026; its code lives in
the private `Book-Friends` repository and its data in a local archive there.

## Setup (one-time)

1. **Enable Pages**: repo Settings → Pages → Source: *Deploy from a branch* →
   Branch `main`, folder `/ (root)`. The `CNAME` file in this repo sets the
   custom domain automatically.
2. **Point DNS at GitHub Pages** (at Squarespace, replacing the old AWS
   records for the ALB/API):
   - Apex `storyloki.com` — four **A** records:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` — **CNAME** → `jamoke.github.io`
   - Delete the old records pointing at the AWS load balancer and
     `api.storyloki.com` / `api-dev.storyloki.com` / `books-dev` CNAMEs.
3. Back in repo Settings → Pages, wait for the DNS check, then tick
   **Enforce HTTPS** (GitHub provisions the certificate).

Changes to `index.html` on `main` go live within a minute or two.
