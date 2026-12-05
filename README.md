# Deltona Wellness & Psychiatry Clinic — live site

Production files for **deltonawellnesspsychiatry.com** (Netlify project `deltona-wellness`).

## Read this first

- **This is the built site, not source code.** The original React/Vite source was lost. These are the exact files Netlify serves (deploy `6a231bb4a6725d4d1bfa69c6`, published Jun 5, 2026), verified file by file against the live site.
- **There is no build step.** If this repo is ever linked to Netlify, leave the build command empty and set the publish directory to the repo root.
- **Never deploy `deltona-wellness-rebuild` here.** That repo is a partial rebuild whose admin portal is a placeholder; deploying it would wipe the live admin portal.
- **Payments are live (Stripe).** Do not touch anything in the payment path (`stripe-webhook`, `create-checkout-session`).
- **Netlify adds a "Phone Number Correction" snippet** to every page at serve time. It is intentionally not in these files, so it isn't injected twice.

## Rollback

Netlify → `deltona-wellness` → Deploys → open deploy from **Jun 5, 2:55 PM** → **Publish deploy**.

---
Crafted by [Finesse Media](https://finessemedia.pro)
