# Abacubby

A free reading, writing and math web app for children aged 4 to 13. The Grade 3 to 8 units cover topics from the Ontario curriculum.

Live site: https://abacubby.vercel.app

## What's here

| Path | What it is |
|---|---|
| `public/index.html` | The whole app: landing page, parent sign-in, lessons, Grown-ups page, legal text |
| `public/vendor/supabase.js` | Supabase client, for parent accounts and saved progress |
| `public/img`, `public/fonts` | Landing page screenshots, and the Andika and Nunito fonts (SIL Open Font License) |
| `vercel.json` | Hosting settings and security headers |
| `docs/google-sign-in.md` | How to switch on "Continue with Google" |

There is no build step. To run it locally, serve the `public` folder:

```bash
npx serve public
```

Pushing to `main` updates the live site.

The Supabase address and publishable key in `index.html` are meant to be public. Row-level security keeps each family's data private. Never add a `service_role` or secret key to this repository.
