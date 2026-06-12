# Research: sources/rust/src/tools/rust-analyzer/.vscode/tasks.json

## Purpose
This file defines VS Code task automation for building the rust-analyzer VS Code extension, compiling the Rust server, and preparing extension tests. It supplies the task labels consumed by `launch.json`.

## Important APIs/Data Structures
The task list uses VS Code task fields: `label`, `group`, `type`, `script`, `path`, `command`, `problemMatcher`, `dependsOn`, and `isBackground`. Key labels are `Build Extension in Background`, `Build Extension`, `Build Server`, `Build Server (Release)`, `Pretest`, and combined server-plus-extension tasks.

## Control Flow
Individual npm tasks run in `editors/code/`; shell tasks run Cargo commands from the workspace. Composite tasks use `dependsOn` to execute server and extension builds before debug launch. Problem matchers translate TypeScript and Rust compiler diagnostics into VS Code Problems entries.

## Dependencies
The npm tasks depend on scripts named `watch`, `build`, and `pretest` in the extension package. Rust server tasks depend on Cargo workspace package `rust-analyzer`. `$tsc-watch`, `$tsc`, and `$rustc` problem matchers are VS Code-provided integration points.

## Integration Points
`launch.json` references these labels through `preLaunchTask`, so this file is part of the extension developer workflow. Cargo package selection keeps server builds focused on the LSP binary package instead of all workspace crates.

## Risks
Changing task labels or extension package script names breaks debug configurations. Background watch tasks must be correctly recognized by `$tsc-watch`; otherwise launches may wait indefinitely or proceed too early. Composite tasks specify a Rust problem matcher even though one dependency is TypeScript, so diagnostics still depend on child task matchers.

## Test/Build Signals
Build success is reported through TypeScript and rustc problem matchers. The `Pretest` task is the setup signal for the unit-test launch profile, and release/debug server tasks signal whether `target/release/rust-analyzer` or `target/debug/rust-analyzer` should be available.
