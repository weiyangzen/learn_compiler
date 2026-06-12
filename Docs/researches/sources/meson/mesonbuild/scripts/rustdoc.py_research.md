# Research: sources/meson/mesonbuild/scripts/rustdoc.py

## Purpose
Generates Rust documentation for Meson Rust targets by reconstructing suitable `rustdoc` invocations from target introspection data.

## Important APIs/Data Structures
`Rustdoc` is a callable worker factory with per-machine rustdoc command storage and warning tracking. `run_and_confirm_success()` wraps command execution and prints generated doc locations. `get_nonwrap_subprojects()` filters subprojects that are not wrap-provided.

## Control Flow
`run(args)` changes to the build directory, loads Meson build data, computes eligible subprojects, creates a tempdir, and runs `run_tool_on_targets(Rustdoc(...))`. For each Rust source block, `Rustdoc.__call__` filters tests, extracts crate name and env variables, drops rustc-only args, adds sources and `--document-private-items`, then yields a rustdoc coroutine.

## Dependencies
Depends on Meson `build.load`, Rust compiler `get_rust_tool('rustdoc')`, `PerMachine`, `MachineChoice`, wrap resolver, and `run_tool.py`.

## Integration Points
Provides Meson's rustdoc developer command, using existing build introspection rather than re-detecting Rust targets.

## Risks
Argument translation from rustc to rustdoc is heuristic. Targets without crate names are skipped. Missing rustdoc is warned once per machine. Wrap filtering may exclude desired dependency docs.

## Test/Build Signals
Successful docs print `Generated doc/<crate>`. Tests should cover host/build machines, missing rustdoc, test targets, env-set args, crate-name extraction, and subproject filtering.
