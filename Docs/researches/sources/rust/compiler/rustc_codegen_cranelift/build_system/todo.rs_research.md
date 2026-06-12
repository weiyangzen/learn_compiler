# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/todo.rs

## Purpose

`todo.rs` implements the `check-todo` command that rejects task-marker comments in tracked source-like files and tells contributors to use FIXME for long-lived notes.

## Important APIs/Data Structures

Important APIs/data are `EXTENSIONS`, `has_supported_extension`, `list_tracked_files`, and `run() -> !`. The marker string is constructed from lowercase text to avoid matching the checker itself.

## Control Flow

`run` lists tracked files with `git ls-files -z`, filters by supported extensions, reads UTF-8 contents, scans each line for the marker, prints file/line diagnostics, counts errors, and exits with zero or one.

## Dependencies

Dependencies are git, filesystem reads, UTF-8 source files, supported-extension policy, and process exits.

## Integration Points

It integrates with `main.rs` as the `check-todo` command and can be used in CI before merging cg_clif changes.

## Risks

Risks include false positives in generated or quoted text, false negatives in unsupported file types, panics on non-UTF-8 tracked files with supported extensions, and reliance on running inside a git checkout.

## Test/Build Signals

Signals are `./y.sh check-todo` exiting zero when no markers are present and printing precise diagnostics when they are found.
