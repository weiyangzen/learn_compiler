# Research: sources/llvm-project/mlir/utils/vscode/.vscode/tasks.json

## Purpose
This file defines VS Code tasks for compiling the MLIR extension during local development. It provides one explicit compile task and one default background watch task.

## Important APIs/Data Structures
The root task schema uses `version: 2.0.0`. The `compile` task is an npm task in the `build` group, uses a dedicated hidden panel, and attaches the `$tsc` problem matcher. The `watch` task is also an npm task, is marked `isBackground: true`, is the default build task, uses the same presentation settings, and attaches `$tsc-watch`.

## Control Flow
Manual build execution runs `npm run compile`, which maps through `package.json` to TypeScript compilation in watch mode. Debugging normally starts the `watch` task through `launch.json`, waits for the `$tsc-watch` background matcher, and then launches the extension host.

## Dependencies
The tasks depend on npm, the scripts declared in `package.json`, TypeScript diagnostics compatible with VS Code's `$tsc` and `$tsc-watch` matchers, and local dependencies installed from `package-lock.json`.

## Integration Points
The `watch` task is referenced by `.vscode/launch.json` as the pre-launch task. Both tasks integrate with `tsconfig.json` for actual compiler options and with VS Code's Problems panel for diagnostic reporting.

## Risks
The `compile` script in `package.json` uses `tsc -watch -p ./`, so even the non-background `compile` task may not terminate like a conventional one-shot build. This can surprise automation or developers expecting a finite build task. If script names change in `package.json`, task execution breaks silently until invoked.

## Test/Build Signals
Successful task execution should show TypeScript diagnostics through `$tsc` or `$tsc-watch` and produce JavaScript in `out`. A useful validation is running the default build task and confirming VS Code recognizes watch mode readiness.
