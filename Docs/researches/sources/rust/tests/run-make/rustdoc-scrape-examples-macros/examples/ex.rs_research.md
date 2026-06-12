# Research: sources/rust/tests/run-make/rustdoc-scrape-examples-macros/examples/ex.rs

## Purpose
This example Rust source feeds the `examples` rustdoc scrape-examples scenario and provides call sites that rustdoc should collect or reject. The source is 27 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `a`, `b`, `c`, `d`, `main`.
- Imports or extern crates visible in the file: `foobar`, `foobar_macro`, `foobar::*`, `foobar_macro::*`.
- Compiler/test-facing attributes include `an_attr_macro`, `an_attr_macro(with_span)`.
- Macro invocations visible in the file include `a_proc_macro!`, `a_rules_macro!`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.
- Macro expansion is part of the effective flow through `a_proc_macro!`, `a_rules_macro!`.

## Dependencies
- Rust imports/extern crates: `foobar`, `foobar_macro`, `foobar::*`, `foobar_macro::*`.
- Compiler behavior is influenced by attributes such as `an_attr_macro`, `an_attr_macro(with_span)`.

## Integration Points
- This file integrates with the `examples` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.
- It participates in rustdoc output, doctest, JSON, scrape-examples, or dep-info validation.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.
