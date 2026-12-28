---
name: bundle-diet
description: Analyze JavaScript/TypeScript web bundles to eliminate dead dependencies, polyfill bloat, and oversized assets.
---

# Bundle Diet

1. Build with bundle stats enabled (Vite/Rollup/Webpack/esbuild metafile).
2. Rank top 10 modules by parsed and gzipped KB.
3. Replace heavy libraries with native Web/Node APIs or tree-shakeable ESM imports.
4. Split non-critical routes with dynamic `import()`.
5. Rebuild and report exact before/after gzipped sizes.
