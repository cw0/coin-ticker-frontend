# coin-ticker-frontend

React + TypeScript single-page app built with Vite. It's the frontend for the coin ticker chart, and it's deployed to the Pi cluster in `kubernetes-pi`.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

The build writes static files to `dist/`.

## Container image

The `Dockerfile` builds the app on `node:24-alpine`, then serves `dist/` with `nginxinc/nginx-unprivileged` on port 8080.

`nginx.conf` sends any path that isn't a file to `index.html`. Single-page apps need this, so routes like `/some/route` load the app instead of returning 404.

## Deployment

Each push to `main` runs `.github/workflows/image.yml`, which builds an image for amd64 and arm64 and pushes it to `ghcr.io/cw0/coin-ticker-frontend`. Tags are `sha-<commit>`, `latest`, and `ci-<run number>`.

Flux in `kubernetes-pi` watches for new `ci-N` tags and rolls out the newest one to the `frontend` namespace. The deploy is automatic, with a check about every five minutes. See the App delivery section of the `kubernetes-pi` README.
