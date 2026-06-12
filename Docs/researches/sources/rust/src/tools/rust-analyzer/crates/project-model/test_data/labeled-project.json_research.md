# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/labeled-project.json

## Purpose

`labeled-project.json` is a `rust-project.json` fixture for build-system labels and custom runnable commands. It models a single crate whose build metadata points at a Bazel-style label and supplies runnable/flycheck command templates using that label.

## Important APIs and Data Structures

- The crate is `hello_world`, rooted at `$ROOT$src/lib.rs`, edition 2018, and marked as a workspace member.
- The crate `build` object contains `label: "//:hello_world"`, `build_file: "$ROOT$BUILD"`, and `target_kind: "bin"`.
- Top-level `runnables` contains a `run` command for `bazel run {label}`, a `flycheck` command invoking `$ROOT$custom-flychecker.sh {label}`, and an intentionally unknown runnable kind.

## Control Flow

The project-json parser associates the build metadata with the crate. `ProjectWorkspace::buildfiles` can expose the crate's `build_file` path for workspace watching. Runnable consumers can substitute `{label}` with the crate label and use the configured program, args, and cwd. Unknown runnable kinds are present to verify forward-compatible ignoring rather than hard failure.

## Dependencies

The fixture depends on project-json build metadata and runnable schema support. It also relies on `$ROOT$` path substitution for the root module, build file, flycheck program, and command working directories.

## Integration Points

This file integrates rust-analyzer project-model with non-Cargo build systems, especially label-driven systems such as Bazel. It connects crate metadata, build-file watching, run command generation, and flycheck command generation without requiring Cargo metadata.

## Risks

Incorrect path or label substitution would break custom run/flycheck actions. Treating unknown runnable kinds as errors would reduce forward compatibility. The crate is declared as `target_kind: "bin"` even though the root module path is `src/lib.rs`, so consumers should use the explicit build metadata rather than infer target behavior from the path alone.

## Test and Build Signals

The expected signals are successful parsing, one workspace crate, `buildfiles()` returning the `$ROOT$BUILD` path after workspace-root joining, runnable commands retaining `{label}` substitution points, and unknown runnable kinds being ignored without rejecting the project.
