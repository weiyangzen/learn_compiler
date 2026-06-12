# Research: sources/rust/src/tools/rust-analyzer/.vscode/launch.json

## Purpose
This VS Code launch configuration defines the developer debug entry points for the rust-analyzer extension and server. It supports running the extension against an installed server, a locally built debug server, a locally built release server, a release server while other extensions remain enabled, and debugger attachment to an already running server.

## Important APIs/Data Structures
The important data is VS Code's `version`, `configurations`, `preLaunchTask`, `env`, `args`, `outFiles`, and debugger `type` fields. The Rust server selection is carried through the `__RA_LSP_SERVER_DEBUG` environment variable, pointing to either `target/debug/rust-analyzer` or `target/release/rust-analyzer`.

## Control Flow
Launch flows start in VS Code's debug runner. Most extension-host configurations first execute a build task, start `${execPath}` as an extension host, load `${workspaceFolder}/editors/code`, and pass logging arguments for `rust-lang.rust-analyzer`. Attach configurations skip build and connect a native debugger to a selected process.

## Dependencies
The file depends on task labels from `.vscode/tasks.json`, compiled JavaScript under `editors/code/out`, VS Code's extensionHost debug adapter, LLDB for Rust native attach, and `cppvsdbg` for Windows attach.

## Integration Points
It integrates the TypeScript VS Code extension, the Rust LSP server binary, and platform debuggers. It also connects extension unit tests by pointing `--extensionTestsPath` at `editors/code/out/tests/unit`.

## Risks
Task label drift breaks `preLaunchTask` resolution. Incorrect `__RA_LSP_SERVER_DEBUG` paths silently test the wrong server. The "Run With Extensions" profile disables only the published rust-analyzer extension, so unrelated extensions can still influence debugging. LLDB attach may require host ptrace permissions.

## Test/Build Signals
Successful use is signaled by completion of `Build Extension`, `Build Server and Extension`, `Build Server (Release) and Extension`, or `Pretest`, followed by an extension host with rust-analyzer logs. Native attach requires the server binary to exist and be debuggable.
