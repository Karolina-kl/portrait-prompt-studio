# Portrait Prompt Studio

This repository now includes a deployment-ready Node.js service.

## Run locally

```bash
npm install
npm start
```

The service listens on `PORT` (default `3000`) and provides:

- `GET /health` → health check payload for platforms like Render, Railway, Fly.io, and Kubernetes.
- `GET /` → basic service metadata response.

## Docker

```bash
docker build -t portrait-prompt-studio .
docker run -p 3000:3000 portrait-prompt-studio
```
