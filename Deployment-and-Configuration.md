# Deployment and Configuration

TalntFlow AI deploys to **Vercel**. The build uses Nitro, which detects Vercel and emits the Build Output API: static assets plus one Node function for server rendering and server functions. `vercel.json` pins `npm ci` and `npm run build`.

## Deploy your own copy

**Option A: Vercel CLI**

```sh
npx vercel login
npx vercel deploy --prod
```

**Option B: automatic deploys from Git**

1. Fork or clone the repository to your GitHub account.
2. In Vercel, choose **Add New → Project** and import the repository. Keep the settings from `vercel.json`.
3. Every push to `main` then deploys to production, and every pull request gets a preview URL.

For an existing CLI-linked project, `npx vercel git connect` turns on Git deploys.

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | No | Enables Claude for the [[TalntFlow Agent]] and the scorecard summaries. Without it, the local engines run and the offline banner shows. |

Set it under **Project → Settings → Environment Variables**, then redeploy. Locally, put it in `.env` (copy `.env.example`).

Use Node.js **22.12 or newer**. Vercel's current default, 24.x, works.

## Before you add the Claude key

v1.0 has no sign-in. On a public URL, anyone can trigger agent runs that spend your key's budget, and each run makes up to 8 model calls.

- [ ] Put the deployment behind authentication or **Vercel Deployment Protection**.
- [ ] Set a monthly **spend limit** on the key in the Anthropic Console.
- [ ] Don't store real candidate data in the demo build. See [[Data and Privacy]].

## Building locally

```sh
npm run build                       # default Nitro preset
NITRO_PRESET=vercel npm run build   # reproduce the Vercel output in .vercel/output
```

## Why Vercel

The app is server-rendered, so there's no static `index.html` for a plain single-page-app host to serve. Nitro's Vercel output works with no extra configuration. Vercel functions also allow the minute-long agent runs. An earlier Netlify config was removed in v1.0 because its single-page-app redirect couldn't serve this app.
