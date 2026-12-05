# structuradesignbuildltd.com

Compact project context from setup conversation (Dec 5, 2026).

## Domain & Registrar
- **Domain:** `structuradesignbuildltd.com`
- **Registrar:** Spaceship.com (expires Dec 5, 2027)
- **Billing note:** To remove your only saved payment method on Spaceship, disable auto-renew / cancel active subscriptions in **Subscription Manager** first (or contact Spaceship Support via live chat / `support@spaceship.com` if the UI still blocks deletion).

## Cloudflare Setup (Done)
- Added `structuradesignbuildltd.com` to Cloudflare (Free plan).
- Updated Spaceship custom nameservers to:
  - `angelina.ns.cloudflare.com`
  - `otto.ns.cloudflare.com`
- Cloudflare status is **Active**.

## GitHub Pages Setup (In Progress)
- **GitHub User:** `SabitMolla` (`SabitMolla.github.io`)
- **Target:** Dedicated/specific GitHub repository for this site (one custom domain per repo; `CNAME` file included in this directory).

### Required Cloudflare DNS Records (Start with **DNS only** / grey cloud)
1. **Delete** the 2 old Spaceship `A` records (`54.149.79.189`, `34.216.117.25`).
2. **Add 4 `A` records** for `@`:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
3. **Add 1 `CNAME` record** for `www`:
   - Target: `SabitMolla.github.io`

### Remaining Steps
1. Verify all 5 DNS records above in Cloudflare (**DNS → Records**) are **DNS only** (grey cloud) and old Spaceship `A` records are removed.
2. Push this project to the target GitHub repository.
3. In the GitHub repo, go to **Settings → Pages**:
   - Set **Build and deployment** source.
   - Set **Custom domain** to `structuradesignbuildltd.com` and click **Save**.
   - Wait for DNS check to pass, then enable **Enforce HTTPS**.
4. *(Optional)* In Cloudflare **SSL/TLS → Overview**, set encryption mode to **Full** (or **Full (strict)**), then toggle the DNS records to **Proxied** (orange cloud).
