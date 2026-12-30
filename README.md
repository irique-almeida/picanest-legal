# Pica Nest — legal pages (public)

Static **Privacy Policy**, **Terms of Service** and **account deletion** pages for [Pica Nest](https://github.com/irique-almeida/pica-nest) (App Store / Google Play).

**Source of truth for wording:** `pica-nest` → `npm run build:legal` → copy `website/` here and push.

## Live URLs (GitHub Pages)

After **Settings → Pages → Build and deployment → Source: GitHub Actions** is enabled:

| Use | URL |
| --- | --- |
| Home | https://irique-almeida.github.io/picanest-legal/ |
| Privacy (EN) | https://irique-almeida.github.io/picanest-legal/en/privacy.html |
| Terms (EN) | https://irique-almeida.github.io/picanest-legal/en/terms.html |
| Delete account (EN) | https://irique-almeida.github.io/picanest-legal/en/delete-account.html |
| Privacidade (PT) | https://irique-almeida.github.io/picanest-legal/pt/privacidade.html |
| Termos (PT) | https://irique-almeida.github.io/picanest-legal/pt/termos.html |
| Eliminar conta (PT) | https://irique-almeida.github.io/picanest-legal/pt/eliminar-conta.html |

Contact: [privacy@picanest.com](mailto:privacy@picanest.com)

## Update flow

1. In `pica-nest`, edit `legal.pp.*` or `legal.tos.*` in `i18n/en.json` and `i18n/pt.json`.
2. Run `npm run build:legal`.
3. Copy everything from `pica-nest/website/` into this repo (overwrite).
4. Commit and push to `main` → Pages redeploys automatically.

Optional later: custom domain (e.g. `www.picanest.com`) in **Pages → Custom domain**.