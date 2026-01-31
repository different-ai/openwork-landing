# Embed OpenWork in the landing page (proposal)

This document proposes how to add a live OpenWork demo to the landing site without changing the OpenWork product yet. It focuses on a Next.js + Vercel deployment, a default cloud OpenCode server, and a low-cost VPS recommendation.

## Goals
- Let visitors try OpenWork from the landing page
- Default to a hosted OpenCode instance
- Keep the demo safe (limited permissions, isolated workspace)

## Recommended path (lowest effort)
1. Wrap or migrate the landing to Next.js on Vercel.
2. Add a `/app` or `/demo` route.
3. Render an iframe that points to a hosted OpenWork Web UI build.
4. Pass a default server URL via env or query string.

Why iframe first: it avoids heavy refactors, keeps the landing fast, and lets the OpenWork UI ship independently.

## Alternative paths
### A. Full Next.js embed
- Convert `index.html` to `app/page.tsx` and add a new `app/demo/page.tsx`.
- Load the OpenWork UI bundle directly inside Next (micro-frontend).
- Use Vercel envs for the default server, labels, and safety flags.

### B. Keep static landing
- Keep `index.html` static.
- Add a CTA that links to `https://app.openwork.ai` where the demo lives.
- The demo app can still run on Vercel with env-based config.

## Default server configuration (Next.js + Vercel)
Suggested environment variables:

```
NEXT_PUBLIC_OPENCODE_SERVER_URL=https://opencode-demo.openwork.ai
NEXT_PUBLIC_OPENCODE_SERVER_LABEL=OpenWork Cloud Demo
NEXT_PUBLIC_OPENCODE_PROXY_URL=/api/opencode
OPENCODE_SERVER_USERNAME=opencode
OPENCODE_SERVER_PASSWORD=change-me
```

Behavior:
- The client UI pre-fills the server picker with `NEXT_PUBLIC_OPENCODE_SERVER_URL`.
- If `NEXT_PUBLIC_OPENCODE_PROXY_URL` is set, route all API traffic through a Next.js API route that injects Basic Auth.
- If you skip the proxy, configure CORS on the server (see below).

## Server proxy (recommended)
If you want to keep auth credentials out of the browser:

1. Add a Next.js API route (for example `/api/opencode/*`) that forwards requests to the remote OpenCode server.
2. Store `OPENCODE_SERVER_USERNAME` and `OPENCODE_SERVER_PASSWORD` in Vercel server-only envs.
3. Point the client at `NEXT_PUBLIC_OPENCODE_PROXY_URL`.

This avoids exposing credentials in the client bundle while keeping the demo experience seamless.

## OpenCode server setup (cloud instance)
OpenWork connects to a remote OpenCode server. For a demo server, use `opencode web` or `opencode serve`:

```
# Install
curl -fsSL https://opencode.ai/install | bash

# Run a web server that is reachable from the landing domain
OPENCODE_SERVER_PASSWORD=change-me \
opencode web --hostname 0.0.0.0 --port 4096 --cors https://openwork.ai
```

Notes:
- `opencode web` serves a web UI and API.
- `opencode serve` runs the API only (good for OpenWork clients).
- Set `OPENCODE_SERVER_PASSWORD` for any public access.
- If you skip a proxy, use `--cors https://openwork.ai`.

## Demo safety guardrails
Run OpenCode with a restricted `opencode.json`:

```
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "*": "ask",
    "bash": "deny",
    "edit": "deny",
    "read": {
      "*": "allow",
      "*.env": "deny",
      "*.env.*": "deny",
      "*.env.example": "allow"
    }
  },
  "server": {
    "hostname": "0.0.0.0",
    "port": 4096,
    "cors": ["https://openwork.ai"]
  }
}
```

Recommended demo hygiene:
- Use a throwaway workspace directory.
- Run the server as a non-root user.
- Reset the workspace on a schedule (cron or container rebuild).
- Keep logs and rate limits at the reverse proxy.

## VPS recommendation (best value)
Based on public pricing pages, the best price/performance for a small demo server is:

- Hetzner Cloud shared plans (examples):
  - CX23 (2 vCPU / 4 GB) from ~EUR 3.49/mo
  - CPX11 (2 vCPU / 2 GB) around EUR 4.99/mo
- DigitalOcean Basic Droplets:
  - 1 vCPU / 1 GB: $6/mo
  - 1 vCPU / 2 GB: $12/mo

Recommendation: start with Hetzner CX23 or CPX11 for a low-cost demo. Scale to 4 vCPU / 8 GB if you expect concurrent sessions.

## Suggested rollout steps
1. Deploy a demo OpenCode server on a small VPS.
2. Put it behind a domain (`opencode-demo.openwork.ai`) with TLS.
3. Add a Next.js `/demo` page that iframes the OpenWork Web UI.
4. Default the server URL via Vercel envs.
5. Monitor usage and lock down permissions as needed.

## References
- OpenWork connects to remote OpenCode servers via URL (client mode).
- OpenCode web server docs: `opencode web --cors <domain>` and `OPENCODE_SERVER_PASSWORD`.
