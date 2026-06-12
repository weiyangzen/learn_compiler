# Research: sources/rust/tests/run-make/split-debuginfo/foo.rs

## Purpose
This Rust crate fixture participates in the `split-debuginfo` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 15 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `print`, `make_foo`, `main`.
- Named types/constants/statics include `Foo`.
- Macro invocations visible in the file include `println!`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.
- Macro expansion is part of the effective flow through `println!`.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/split-debuginfo/main.rs`.

## Integration Points
- This file integrates with the `split-debuginfo` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `main.rs`.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.
