# Code Heat Atlas

[![Docs](https://github.com/ghostland-dev/code-heat-atlas/actions/workflows/pages.yml/badge.svg)](https://ghostland-dev.github.io/code-heat-atlas/)
[![Live demo](https://img.shields.io/badge/demo-live-f97316)](https://ghostland-dev.github.io/code-heat-atlas/demo/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-r157-000000?logo=three.js&logoColor=white)](https://threejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Visualise code complexity and technical-debt hotspots in 3D. Each directory of a repository becomes a block in a Three.js scene: **size** shows how much code it holds, **colour** shows how complex it is. Dashboards, reports and project views sit around the 3D atlas.

- **Live demo:** https://ghostland-dev.github.io/code-heat-atlas/demo/
- **Documentation:** https://ghostland-dev.github.io/code-heat-atlas/

> **Status: UI prototype.** The interface is complete, but metrics come from sample data in `src/utils/mockData.ts`. Connecting a real analysis engine is on the [roadmap](https://ghostland-dev.github.io/code-heat-atlas/roadmap/).

## Features

- **3D atlas**: animated Three.js scene where each directory is a block, sized by lines of code and coloured by complexity (blue < 40, orange < 70, red ≥ 70)
- **Dashboard**: repository picker, overall health, technical debt in days, critical issues and language breakdown
- **Metrics panel**: complexity, coverage, duplication, bugs and vulnerabilities per file, with a hotspots tab
- **Reports and projects**: generated reports and project tracking by status
- **Account pages**: profile, settings and a GitHub sign-in flow (demo mode)
- Light and dark themes, responsive layout

## Quick start

```bash
git clone https://github.com/ghostland-dev/code-heat-atlas.git
cd code-heat-atlas
npm install
npm run dev        # http://localhost:8080
```

| Script | Description |
|--------|-------------|
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | ESLint |

## Tech stack

Vite, React 18, TypeScript, Three.js, Tailwind CSS, shadcn/ui (Radix UI), TanStack Query, React Router, Recharts.

## Deployment

- **GitHub Pages**: every push to `main` publishes the documentation and the live demo (`.github/workflows/pages.yml`).
- **Vercel**: [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fghostland-dev%2Fcode-heat-atlas)

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Released under the [MIT License](LICENSE).

## Author

**Ismail Mouyahada**, Software Engineer and DevSecOps
- [GitHub](https://github.com/ghostland-dev)
- [LinkedIn](https://www.linkedin.com/in/ismail-mouyahada/)
- [Website](https://www.ismail-mouyahada.com)
