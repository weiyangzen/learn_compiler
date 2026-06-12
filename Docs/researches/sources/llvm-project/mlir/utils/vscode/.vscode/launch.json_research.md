# Research: sources/llvm-project/mlir/utils/vscode/.vscode/launch.json

## Purpose
This file defines the VS Code debug launch configuration for developing the MLIR extension. It launches an extension host using the current VS Code executable and points it at the workspace as the extension under development.

## Important APIs/Data Structures
The main data structure is a VS Code `launch.json` object with `version` set to `0.2.0` and one configuration named `Run Extension`. The configuration uses `type: extensionHost`, `request: launch`, `runtimeExecutable: ${execPath}`, `args: ["--extensionDevelopmentPath=${workspaceRoot}"]`, and `outFiles: ["${workspaceRoot}/out/**/*.js"]`.

## Control Flow
When a developer starts `Run Extension`, VS Code runs the configured `preLaunchTask` first. That task invokes the npm `watch` script, then the debugger starts a new extension host that loads JavaScript output from `out/**/*.js` and maps it back to TypeScript through source maps.

## Dependencies
This configuration depends on VS Code's extension debugging support, the npm task named `watch`, and compiled JavaScript output under `out`. It also depends on `package.json` scripts and `tsconfig.json` producing output in the expected directory.

## Integration Points
The file integrates with `.vscode/tasks.json` through `preLaunchTask`, with `package.json` through the `watch` npm script, and with the extension entry point declared as `main: ./out/extension`. It is developer tooling rather than shipped extension content.

## Risks
If the npm `watch` task fails or never reaches a background-ready state, debugging will not start cleanly. `${workspaceRoot}` is an older variable form; it still works in many VS Code contexts, but future cleanup might prefer `${workspaceFolder}`. If `outDir` changes in `tsconfig.json`, breakpoints and launched output discovery can stop working.

## Test/Build Signals
The build signal is successful completion or background readiness of the `watch` task. The debug signal is a launched extension host where breakpoints bind to files under `out/**/*.js`. This file has no standalone test.
