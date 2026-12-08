---
title: "Quick Start: Module Boundary — Direct"
description: Stand up a React host that renders a slice directly inside its own component tree, as a plain default-exported component.
---

This guide gets a single React host and one React slice running on your machine as fast as possible. There's no separate production asset host involved — the host itself takes on that responsibility. Direct is React only — there's no Vue equivalent (see [Slice conventions](/glossary/#slice-conventions)). Building a Vue slice into your component tree? Use [Module Boundary — Injected](/quick-start/module-boundary/injected/) instead. Want this without a manifest? See [No Manifest Host](/quick-start/advanced/no-manifest-host/).

## What you'll build

This builds the **Module Boundary — Direct** pattern specifically: the slice renders as a plain component inside the host's own React tree, loaded through `createDynamicModuleBoundary`. Two Vite dev servers running side by side: a host app that owns the page and generates its own import map, and a slice app — a completely separate project — that the host mounts at a route without ever bundling it.

## Prerequisites

Node.js 20 or later, and npm.

## 1. Scaffold the host

The host is an ordinary Vite + React app. In this pattern the host does more than render UI — it also generates and serves the browser import map that lets it resolve a slice's bare specifier at runtime. In a larger production deployment that responsibility might live in its own static asset host; folding it directly into the host here keeps this guide to a single app instead of two.

```bash
npm create vite@latest rmc-quickstart-host -- --template react-ts
cd rmc-quickstart-host
npm install
```

## 2. Install rmc-toolkit into the host

`@rmc-toolkit/core` provides the manifest and import map primitives. `@rmc-toolkit/vite` is the Vite plugin that generates and injects the import map. `@rmc-toolkit/react` is the adapter that mounts slices into a React tree.

```bash
npm install @rmc-toolkit/core @rmc-toolkit/vite @rmc-toolkit/react react-router
```

## 3. Define the manifest

`namespace` is the specifier prefix every slice is addressed under. `assetsOrigin` is where slices are served from in production. `externalDepsOrigin` is the CDN shared dependencies resolve through. `externalDeps` pins the exact version of each shared dependency the import map serves — `react-dom/client` and `react-router` both need the same `react` instance, which `defaultPeerDeps` applies automatically to every entry that doesn't declare its own `peerDeps`. `exactImports` pins `react/jsx-runtime` and `react/jsx-dev-runtime`, the modules the JSX compiler imports on your behalf, to the same React version; without them a slice's production build stops with an error asking for them. `environments.development.sliceOrigins` points a slice's namespace entry at its local dev server instead, only in development.

```ts
import { defineManifest } from "@rmc-toolkit/core";

const REACT = "19.2.7";

export const manifest = defineManifest({
  namespace: "@acme",
  assetsOrigin: "https://assets.example.com",
  externalDepsOrigin: "https://esm.sh",
  externalDeps: [
    { name: "react", version: REACT, peerDeps: false },
    { name: "react-dom/client", version: REACT },
    { name: "react-router", version: "8.1.0" },
  ],
  defaultPeerDeps: ["react"],
  exactImports: {
    "react/jsx-runtime": `https://esm.sh/react@${REACT}/jsx-runtime`,
    "react/jsx-dev-runtime": `https://esm.sh/react@${REACT}/jsx-dev-runtime`,
  },
  environments: {
    development: {
      sliceOrigins: {
        search: "http://localhost:5174",
      },
    },
  },
});
```

Save this as `src/runtime-composition.manifest.ts`.

## 4. Wire the import map into the host's Vite config

`runtimeComposition()` returns two plugins: one injects the generated import map into `index.html` before any module script runs, the other tells Vite not to bundle or rewrite specifiers the import map owns. This is the piece standing in for a separate asset host.

`ownedPackages: "share"` makes the host use the same React as its slices. The slice renders inside the host's React tree, so both sides must use one React instance, or the first hook a slice calls fails. With `"share"`, every bare import of a package the manifest pins (`"react"`, `"react-dom/client"`, `"react-router"`, and the JSX runtime the compiler adds) resolves to its import-map specifier instead of being bundled from `node_modules`. That includes imports made by your dependencies. You keep writing `import React from "react"` in host code.

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { runtimeComposition } from "@rmc-toolkit/vite";
import { manifest } from "./src/runtime-composition.manifest";

export default defineConfig({
  plugins: [
    react(),
    ...runtimeComposition({
      manifest,
      environment: "development",
      ownedPackages: "share",
    }),
  ],
});
```

Replace the contents of `vite.config.ts` with this. If you later add a React library whose own code imports a package the manifest doesn't pin (for example `"react-dom"` when only `react-dom/client` is pinned), the build stops and names the `externalDeps` entry to add.

## 5. Add the adapter

`createDynamicModuleBoundary` is a factory: pass it your app's own `React` instance and it returns a `DynamicModuleBoundary` component that resolves a specifier, dynamically imports it, and renders it inside a `Suspense` boundary with error handling. Because it takes React as a parameter, the adapter never imports React itself. With `ownedPackages: "share"`, the `React` you pass it is the import map's copy, the same one the slice imports as `@esm.sh/react`.

```ts
import React from "react";
import { createDynamicModuleBoundary } from "@rmc-toolkit/react";

export const { DynamicModuleBoundary } = createDynamicModuleBoundary(React);
```

Save this as `src/rmc-adapter.ts`.

## 6. Mount a slice by route

Real navigation goes through a router rather than reading `window.location` directly, so slices resolve on every navigation without a full page reload. `useLocation` gives the current path reactively; `resolveRoute` matches that path against the manifest and returns the matching slice's module specifier, or `null` if nothing matches.

```tsx
import { BrowserRouter, Routes, Route, useLocation } from "react-router";
import { resolveRoute } from "@rmc-toolkit/core";
import { DynamicModuleBoundary } from "./rmc-adapter";
import { manifest } from "./runtime-composition.manifest";

function SliceSlot() {
  const location = useLocation();
  const match = resolveRoute(manifest, location.pathname);

  if (!match) {
    return <p>No slice for this route.</p>;
  }

  return (
    <DynamicModuleBoundary
      key={match.specifier} // remount per slice — see the note below
      specifier={match.specifier}
      context={{ route: match, manifest }}
      fallback={<p>Loading...</p>}
      errorFallback={<p>Unable to load this section.</p>}
    />
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="*" element={<SliceSlot />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

Replace the contents of `src/App.tsx` with this. The host is done — the next steps build the slice it's pointing at.

**Why the `key`:** react-router v7+ wraps every navigation in `React.startTransition`. Through `@rmc-toolkit/react` 0.5.2, `DynamicModuleBoundary`'s internal `Suspense` instance persists across specifier changes, and a transition that suspends against an already-mounted boundary makes React keep the *old* slice on screen while it waits — the suspended render never commits, any interleaving state update restarts the transition, and the URL changes without the new slice ever rendering. `key={match.specifier}` mounts a fresh boundary per slice instead; a boundary newly mounted during a transition shows its fallback immediately, so the navigation commits. Releases after 0.5.2 key the internal `Suspense` by specifier themselves, making the host-side `key` unnecessary (though harmless). This is the same rule hand-rolled loaders already follow — see [Dynamic Module Loading](/technical-implementation/#dynamic-module-loading): key the loaded module by resolved module path.

## 7. Scaffold the slice

A slice is a separate, independently built project with its own `package.json` — the host never bundles it. Scaffold it as a sibling directory to the host, not inside it.

```bash
npm create vite@latest rmc-quickstart-search -- --template react-ts
cd rmc-quickstart-search
npm install @rmc-toolkit/vite @rmc-toolkit/core
```

## 8. Copy the manifest into the slice

Both the host and the slice need to agree on the same manifest. Copy `runtime-composition.manifest.ts` from the host project into this one's `src/` directory unchanged. In a larger project this file would live in a package both sides import instead of being duplicated.

## 9. Build the slice as an ESM library

`defineSliceBuild()` handles the mode-aware setup a slice needs: the dev-server port, a library-build fix for `process.env.NODE_ENV`, and entry-file auto-detection. `createRollupExternal()` externalizes anything the import map owns, so the production build never bundles its own copy of React. `sliceName` determines where that production build lands, matching the URL the host's manifest expects.

```ts
import { defineConfig } from "vite";
import { defineSliceBuild, createRollupExternal } from "@rmc-toolkit/vite";
import { manifest } from "./src/runtime-composition.manifest";

export default defineConfig(({ mode }) => {
  const sliceBuild = defineSliceBuild({ mode, devPort: 5174, sliceName: "search" });

  return mode === "development"
    ? sliceBuild
    : {
        ...sliceBuild,
        build: {
          ...sliceBuild.build,
          rollupOptions: { external: createRollupExternal(manifest) },
        },
      };
});
```

Replace the contents of `vite.config.ts` with this.

## 10. Write the slice

A slice built for `DynamicModuleBoundary` default-exports a plain component. It imports React through the import map's external prefix rather than the bare `"react"` specifier, since the prefixed form is what the host's import map actually owns. If a slice file imports `"react"` instead, `npm run build` stops and names the specifier to use.

```tsx
import React from "@esm.sh/react";

const SearchSlice = () => <div data-slice="search">Search slice loaded</div>;

export default SearchSlice;
```

Save this as `src/index.tsx` — `defineSliceBuild()` looks for `src/index.tsx` first, then `src/index.ts`.

## 11. Run both together

Start the slice first, then the host, in two separate terminals.

```bash
npm run dev
```

Run this in the slice's directory (`rmc-quickstart-search`) — it starts on port 5174, matching `devPort` above.

```bash
npm run dev
```

Run this in the host's directory (`rmc-quickstart-host`).

Visit `http://localhost:5173/search`. The host resolves the route, fetches the slice through the import map, and mounts it.

## Next steps

- [Quick Start: Module Boundary — Injected](/quick-start/module-boundary/injected/) — the React-and-Vue convention for when a slice needs the host's own framework instance instead
- [API Reference](/api-reference/) — every exported method, with implementation notes
- [Multi-Framework Demo](/demo/) — a larger, multi-framework reference implementation
