# Research: sources/rust/tests/run-make/rustdoc-scrape-examples-macros/src/proc.rs

## Purpose
This Rust crate fixture participates in the `src` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 39 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `a_proc_macro`, `an_attr_macro`.
- Imports or extern crates visible in the file: `proc_macro`, `proc_macro::*`.
- Compiler/test-facing attributes include `proc_macro`, `proc_macro_attribute`.
- Macro invocations visible in the file include `unreachable!`, `vec!`.

## Control Flow
- Control enters through the declared Rust item(s) `a_proc_macro`, `an_attr_macro`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Macro expansion is part of the effective flow through `unreachable!`, `vec!`.

## Dependencies
- Rust imports/extern crates: `proc_macro`, `proc_macro::*`.
- Compiler behavior is influenced by attributes such as `proc_macro`, `proc_macro_attribute`.

## Integration Points
- This file integrates with the `src` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
