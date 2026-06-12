# Research: sources/rust/tests/run-make/rustdoc-scrape-examples-dep-info/examples/ex.rs

## Purpose
This example Rust source feeds the `examples` rustdoc scrape-examples scenario and provides call sites that rustdoc should collect or reject. The source is 6 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `a_test`.
- Compiler/test-facing attributes include `test`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.
- Test harness or doctest execution can call the annotated/test items when the harness builds with test mode.

## Dependencies
- Compiler behavior is influenced by attributes such as `test`.

## Integration Points
- This file integrates with the `examples` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.
