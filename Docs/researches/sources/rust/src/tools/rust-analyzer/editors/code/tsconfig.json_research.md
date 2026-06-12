# Research: sources/rust/src/tools/rust-analyzer/editors/code/tsconfig.json

## Purpose
This is the main TypeScript compiler configuration for the rust-analyzer VS Code extension. It defines strict TypeScript behavior, Node/ES module semantics, emitted output layout, and source/test inclusion for `npm run typecheck`.

## Important APIs/Data Structures
- `extends` uses `@tsconfig/strictest/tsconfig.json` as the baseline.
- `compilerOptions.module` is `NodeNext` and `moduleResolution` is `nodenext`.
- `target` and `lib` are `ES2024`, while the package build script targets Node 20 with esbuild.
- `outDir` is `out`, `rootDir` is `.`, source maps are enabled, and generated newlines are `lf`.
- `exactOptionalPropertyTypes` is temporarily disabled with a FIXME reference.
- `exclude` omits `node_modules`, `.vscode-test`, and `out`.
- `include` covers `src` and `tests`.

## Control Flow
The TypeScript compiler reads this file during `npm run typecheck`. The build script itself bundles from `src/main.ts` with esbuild, but this config defines typechecking and test compilation boundaries. The ESLint-specific config extends this file and adds lint-only inclusions.

## Dependencies
It depends on the `@tsconfig/strictest` package, TypeScript's NodeNext resolution logic, VS Code/Node type packages from `package.json`, and the local `src` and `tests` trees.

## Integration Points
This config anchors the extension's TypeScript contract. It must align with `package.json`'s `type: commonjs`, esbuild output format `cjs`, VS Code extension host expectations, and the generated `out` directory used by `main` and test scripts.

## Risks
- NodeNext plus CommonJS bundling requires careful alignment between TypeScript checking and esbuild output.
- Changing `rootDir` or `outDir` can break the extension entry point or tests.
- Re-enabling `exactOptionalPropertyTypes` may expose type errors in extension or LSP client objects.
- Excluding `out` is necessary to avoid typechecking generated files.

## Test/Build Signals
Primary signals are `npm run typecheck`, `npm run build`, and `npm run pretest` in `editors/code`. ESLint also indirectly validates this config through `tsconfig.eslint.json`.
