# Research: sources/rust/tests/run-make/type-mismatch-same-crate-name/crateC.rs

## Purpose
This Rust source fixture participates in the `type-mismatch-same-crate-name` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 25 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `crateA`, `crateB`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/type-mismatch-same-crate-name/crateA.rs`, `sources/rust/tests/run-make/type-mismatch-same-crate-name/crateB.rs`.
- Rust imports/extern crates: `crateA`, `crateB`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file integrates with the `type-mismatch-same-crate-name` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- Within the listed set it directly references `crateA.rs`, `crateB.rs`.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.
