# Tirupur Medical Hospital — Unified Portal Hub

A single web entry point providing access to all three Tirupur Medical Hospital Cancer Care portals:

- **Doctor Portal** (`:5502` / Tailscale Funnel `:443`)
- **Patient Portal** (`:5501` / Tailscale Funnel `:8443`)
- **Data Entry Portal** (`:5503` / Tailscale Funnel `:10000`)

## Deploy to Vercel

1. Push this `portal-hub` folder to a GitHub repository.
2. Import the repository in [Vercel](https://vercel.com/new).
3. Framework Preset: **Other** (configured automatically by `vercel.json` with `outputDirectory: "public"`).
4. Click **Deploy**.

When opened on a deployed HTTPS domain (e.g. `*.vercel.app`), the hub automatically defaults to the **Tailscale Public** HTTPS links. When opened on `localhost`, it defaults to **Localhost** ports.

## Run Locally

```bash
node server.js
```

Then open `http://localhost:5500`.
