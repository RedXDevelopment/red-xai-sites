# Red-XAI Sites

RXAIMail and the Red Secrets Portal — the two static web apps for Red-XAI LLC.

## Layout

- `rxaimail/` — RXAIMail, the @red-xai.com / @rxaimail.com webmail app with
  Red Secrets encryption built in. Served as `index.html`.
- `red-secrets-portal/` — Red Secrets Portal, encrypted texting with Lite
  (RXAI2. tokens) and Full (red-X image) encryption. Served as `index.html`.

Each folder is a single self-contained HTML file — no build step.

## Hosting

Both sites are Cloudflare Pages projects (Free plan):

- `rxaimail` → `rxaimail.pages.dev`, custom domain `rxaimail.com`
- `red-secrets-portal` → `red-secrets-portal-7jy.pages.dev`,
  custom domain `secrets.rxaimail.com`

Connect this repo to each Pages project (Workers & Pages → project →
Settings → Builds & deployments → Connect to Git) so pushes deploy
automatically. Build settings: no build command, output directory is the
site folder (`rxaimail` or `red-secrets-portal`).

## Notes

- The live Surge sites (`rxaimail.surge.sh`, `red-secrets-portal.surge.sh`)
  are the same files; keep them in sync after edits.
- Real `@red-xai.com` / `@rxaimail.com` mailboxes need a mail host with
  MX/SPF/DKIM/DMARC — Pages only hosts the websites.
- The Full-mode red-X image in the portal is a browser recreation of the
  Red-SecretsXAI documented format, not proven identical to the Python SDK
  output.
