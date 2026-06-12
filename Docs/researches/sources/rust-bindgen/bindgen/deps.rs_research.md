# Research: sources/rust-bindgen/bindgen/deps.rs

## Purpose

This module generates Make-style depfile content for parsed bindings. It records an output module target and writes the set of discovered dependency files in escaped form.

## Important APIs and Data Structures

- `pub(crate) struct DepfileSpec` contains `output_module: String` and `depfile_path: PathBuf`.
- `DepfileSpec::write(&self, deps)` writes generated depfile content to `depfile_path`.
- `DepfileSpec::to_string(&self, deps)` builds the escaped `target: dep dep ...` line.

## Control Flow

`write` delegates to `to_string` and writes the result with `std::fs::write`. `to_string` defines a local escape closure that doubles backslashes and escapes spaces, formats the escaped output module followed by `:`, and appends every dependency from the sorted `BTreeSet`.

## Dependencies

The file depends on `std::collections::BTreeSet` and `std::path::PathBuf`. The main codegen module calls `DepfileSpec::write(context.deps())` when `BindgenOptions::depfile` is present.

## Integration Points

`BindgenOptions` owns the optional `DepfileSpec`, and `codegen/mod.rs` triggers writing during codegen before root module emission. The dependency set comes from `BindgenContext::deps()`.

## Risks

- Escaping covers spaces and backslashes but does not add line continuations, quote targets, or handle every possible Make special character.
- The depfile is a single line, which could become long for large header graphs.
- `write` overwrites the depfile path directly.

## Test/Build Signals

The local `escaping_depfile` unit test checks ordering from `BTreeSet` plus escaping for Unix paths, Windows paths, spaces, relative paths, and mixed separators. Runtime signal is successful depfile write logging in `codegen/mod.rs`.
