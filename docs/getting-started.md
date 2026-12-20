# Getting started

## Try it online

The [live demo](https://ghostland-dev.github.io/code-heat-atlas/demo/) runs the latest `main` branch. No installation needed.

## Run it locally

Requirements: Node.js 18 or newer.

```bash
git clone https://github.com/ghostland-dev/code-heat-atlas.git
cd code-heat-atlas
npm install
npm run dev
```

Open http://localhost:8080.

## Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build in `dist/` |
| `npm run preview` | Serve the production build |
| `npm run lint` | ESLint |

## Configuration

| Variable | Description |
|----------|-------------|
| `VITE_GITHUB_CLIENT_ID` | Client ID of your own GitHub OAuth app, for the sign-in button. Optional. |

Put it in a `.env.local` file at the project root.

## Deploy

- **GitHub Pages**: `.github/workflows/pages.yml` builds this documentation and the app with `vite build --base=/code-heat-atlas/demo/`, then publishes both.
- **Vercel**: import the repository. `vercel.json` already rewrites every path to `index.html`.
- **Any static host**: serve the `dist/` folder and send unknown paths to `index.html`.
