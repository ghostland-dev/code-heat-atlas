# Architecture

Code Heat Atlas is a single-page app with no backend: everything runs in the browser.

```mermaid
flowchart TB
    R[React Router] --> P[Pages<br/>Index, Dashboard, Reports, Projects, Docs, Profile, Settings]
    P --> V[CodeVisualization<br/>Three.js scene]
    P --> M[MetricsPanel<br/>shadcn/ui + Recharts]
    V --> D[(mockData.ts)]
    M --> D
    A[LocalAuthProvider] --> P
```

## Source layout

| Path | Role |
|------|------|
| `src/App.tsx` | Providers (TanStack Query, auth, tooltips) and routes |
| `src/pages/` | One component per route |
| `src/components/CodeVisualization.tsx` | Three.js scene: camera, lights, one block per directory, resize handling |
| `src/components/MetricsPanel.tsx` | Overview and hotspot tabs |
| `src/components/ui/` | shadcn/ui components (Radix UI + Tailwind CSS) |
| `src/utils/mockData.ts` | Sample repositories, directories and file metrics, with their TypeScript types |
| `src/utils/authUtils.tsx` | Local session and GitHub OAuth redirect (demo mode) |

## Data model

```ts
interface DirectoryMetrics {
  id: string;
  name: string;
  path: string;
  complexity: number;      // 0–100
  linesOfCode: number;
  files: number;
  bugsCount: number;
  vulnerabilitiesCount: number;
}
```

A real analysis engine only has to produce these shapes (`RepoMetrics`, `DirectoryMetrics`, `FileMetrics`) for the UI to render it.

## Routing on GitHub Pages

The app uses normal URLs (`BrowserRouter`) by default. When it is built under a sub-path, as for the GitHub Pages demo, it switches to hash URLs (`HashRouter`) so that reloading a deep link still works on a static host.
