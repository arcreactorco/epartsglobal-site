# epartsglobal-site

Minimal static site for `epartsglobal.com` — hosts the privacy policy
(required by the Amazon SP-API Private Developer registration) plus a
small landing page at the apex.

## What's here

- `index.html` — landing page at `https://epartsglobal.com/`
- `privacy.html` — privacy policy at `https://epartsglobal.com/privacy`
- `CNAME` — GitHub Pages custom-domain binding (`epartsglobal.com`)

## Hosting

GitHub Pages on this repo. Apex DNS at GoDaddy points to GitHub Pages
servers via four A records:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

The existing `www.epartsglobal.com` Shopify mapping is unaffected.

## Background

Stood up 2026-06-10 to unblock the Amazon SP-API Developer Profile
registration filed under `sales@epartsglobal.com`. Amazon's prior
submission (May 24 2026) was rejected for an insufficient answer to a
Data Protection Policy network-security question; the privacy URL field
also pointed to `chargingsystemsinc.com/privacy` which exposed the
parent entity unnecessarily. This site solves both — substantive
ePartsGlobal-branded privacy policy at a real ePG URL.

Future ePartsGlobal full-site work can replace `index.html` without
disturbing `/privacy`.

See [company-docs runbook](https://github.com/arcreactorco/company-docs/blob/main/runbooks/2026-06-08-amazon-sp-api-private-developer-registration.md)
for the broader SP-API registration context.
