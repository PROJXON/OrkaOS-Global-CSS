# orka-css

`global.css`: the one stylesheet shared by OrkaChat, OrkaAria, OrkaHR, OrkaAuth and OrkaVault. The same file goes to every app. CSS for one app only stays in that app.

- Edit the files in `parts/`, never `global.css` itself. Colors, type and spacing are in `parts/tokens.css`.
- `node build.mjs` joins the parts into `global.css`.
- `node build.mjs <folder holding the apps>` also refreshes each app's built-in copy, used in local dev and when R2 is down.

Chat and Aria have `data-kit="lite"` on their `<html>`: `lite*` parts apply only there, `kit*` parts only to the other three. The build adds those limits.

Pushing to `main` uploads `global.css` to R2 over the old one, so `ORKA_CSS_URL` never changes. Chat and Aria pick it up in about 10 minutes; HR, Auth and Vault on their next build.

## Setup

1. Cloudflare: create the bucket and connect a custom domain to it.
2. Cloudflare: create an R2 API token with Object Read & Write for that bucket only. Copy its Access Key ID and Secret Access Key (shown once).
3. GitHub, Settings > Secrets and variables > Actions: repository secrets `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` and `CLOUDFLARE_ACCOUNT_ID`, variable `R2_BUCKET` (the bucket's name).
4. Every app: `ORKA_CSS_URL=https://<the custom domain>`.
