# Executor Explorer

Executor Explorer is a React app for looking up Wormhole Executor transactions and browsing deployment addresses. The app has a network selector for Mainnet and Testnet.

## Run locally

Use Node.js 24.22.2 to match the repository's CI workflows, then install the locked dependencies and start Vite:

```sh
npm ci
npm run dev
```

Open `http://localhost:5173/executor-explorer/` when Vite uses its default port. Keep the `/executor-explorer/` prefix: it is the Vite base path used for GitHub Pages. The app uses hash routing; for example, the Addresses view is at `http://localhost:5173/executor-explorer/#/addresses`.

There is no local API server to start. Transaction lookups use the Executor API for the selected network (`executor.labsapis.com` for Mainnet and `executor-testnet.labsapis.com` for Testnet). The Addresses view also uses the public Registry API at `registry-api.wormholelabs.xyz`. The browser needs network access to those services to load data.

## Check changes

```sh
npm run build
npx prettier --check .
```

These are the two checks in the pull request workflow. The production build is written to `dist/`. To serve that build locally, run `npm run preview` and open `http://localhost:4173/executor-explorer/` if Vite uses the default preview port.
