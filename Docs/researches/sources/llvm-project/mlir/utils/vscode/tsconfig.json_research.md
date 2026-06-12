# Research: sources/llvm-project/mlir/utils/vscode/tsconfig.json

## Purpose
This TypeScript configuration controls compilation of the MLIR VS Code extension source. It compiles files under `src` to CommonJS JavaScript in `out` with source maps.

## Important APIs/Data Structures
The `compilerOptions` set `module` to `commonjs`, `target` to `es6`, `outDir` to `out`, `rootDir` to `src`, `sourceMap` to `true`, and `skipLibCheck` to `true`. The project includes `src` and excludes `node_modules` plus `.vscode-test`.

## Control Flow
When `tsc -p ./` or the package scripts run, TypeScript reads this file, discovers source files under `src`, type-checks/transpiles them according to these options, emits JavaScript and source maps under `out`, and ignores excluded directories.

## Dependencies
The config depends on TypeScript, Node/VS Code type packages from `package.json`, and source files under `src`. It is invoked by `package.json` scripts and `.vscode/tasks.json`.

## Integration Points
`outDir: out` aligns with `package.json` `main: ./out/extension` and `launch.json` `outFiles: ${workspaceRoot}/out/**/*.js`. `sourceMap: true` supports extension-host debugging. The compile/watch scripts are the primary consumers.

## Risks
`skipLibCheck: true` can hide type errors in dependency declarations, trading strictness for faster or less noisy builds. Targeting `es6` and CommonJS must stay compatible with the VS Code engine range. If `rootDir` or `outDir` changes, launch and manifest paths need coordinated updates.

## Test/Build Signals
Useful signals are `npm run compile` or `tsc -p ./` producing `out/extension.js` and source maps without TypeScript diagnostics. Debugging signal comes from breakpoints mapping through generated source maps in the extension host.
