# Research: sources/meson/mesonbuild/scripts/clippy.py

## Purpose

This file implements Meson's Rust Clippy helper. It loads build metadata, discovers `clippy-driver` from configured Rust compilers for each machine, rewrites Rust compiler command parameters into Clippy invocations, and runs them over target source blocks.

## Important APIs/Data Structures

- `ClippyDriver` is a callable target worker used by `run_tool_on_targets()`.
- `ClippyDriver.tools` is a `PerMachine` collection of clippy-driver command lists.
- `warned` suppresses repeated missing-clippy warnings per machine.
- `__call__(target)` yields buffered-output coroutines for Rust source blocks in introspection target dictionaries.
- `run(args)` changes to the build directory, loads build data, creates a temp output directory, and runs the target tool driver.

## Control Flow

`run()` changes the process working directory to the first argument, loads Meson build data, creates a temporary directory, and calls `run_tool_on_targets()` with a `ClippyDriver`.

`ClippyDriver.__init__()` iterates `MachineChoice`, looks up Rust compilers in coredata, and asks each Rust compiler for `clippy-driver`. For each target, `__call__()` scans `target_sources` for Rust blocks, selects the proper machine's clippy command, warns once if missing, and builds a command from compiler parameters.

During command rewriting, options with separate arguments such as `--emit`, `--out-dir`, and `--cap-lints` are handled specially. If `--cap-lints allow` is found, the block is skipped because Clippy would not emit useful diagnostics. Otherwise sources are appended, `--emit metadata` and a temporary `--out-dir` are forced, and the command is yielded for buffered execution.

## Dependencies

The file depends on `.run_tool.run_tool_on_targets`, `.run_tool.run_with_buffered_output`, Meson's `build` loader, `mlog`, `MachineChoice`, `PerMachine`, `tempfile`, `os`, `defaultdict`, and Rust compiler `get_rust_tool()` behavior.

## Integration Points

This script integrates with Meson's target introspection format consumed by `run_tool_on_targets()`, coredata compiler storage, and Rust compiler abstraction. It is meant for generated developer-tool targets or internal commands that run Clippy over Meson-known Rust targets.

## Risks

- It mutates global cwd to the build directory.
- Command rewriting skips arguments following some flags and may mishandle new Rust compiler flags with separate values.
- `break` on `--cap-lints allow` stops processing the current target source block loop path, which intentionally avoids useless Clippy runs but can skip later sources in that block.
- Missing clippy-driver only warns, so a build can appear successful without linting Rust targets.
- It assumes target dictionaries contain `target_sources`, `language`, `compiler`, `machine`, `parameters`, and `sources` in the expected shape.

## Test/Build Signals

Useful signals include Rust projects for host and build machines, missing clippy-driver, targets with `--cap-lints allow`, parameters containing `--emit`, `--out-dir`, and `--cap-lints`, multi-source Rust targets, and verification that Clippy commands write metadata into the temporary directory without linking.
