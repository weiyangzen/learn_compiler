# Research: sources/rust/tests/run-make/rustdoc-scrape-examples-invalid-expr/examples/ex.rs

## Purpose
This example Rust source feeds the `examples` rustdoc scrape-examples scenario and provides call sites that rustdoc should collect or reject. The source is 2 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Named types/constants/statics include `Foo`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.

## Dependencies
- No explicit dependencies are declared in the file; its role is as a standalone fixture compiled or read by the local harness.

## Integration Points
- This file integrates with the `examples` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- The file is very small, so its filename and placement may be as important as its contents.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.
