# Research: sources/rust/tests/rustdoc-ui/doctest/non_local_defs.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI doctest behavior for non local defs. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.
Doc comments in the fixture include: ```; #[macro_export]; macro_rules! a_macro { () => {} }.

## Important APIs/Data Structures
- Attributes that affect rustdoc/compiler behavior: `#[macro_export]`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.
- For doctest fixtures, rustdoc extracts code blocks from documentation comments, synthesizes test crates, and either compiles, runs, merges, or rejects them according to the directives.

## Dependencies
- Compiletest directives: `//@ check-pass`, `//@ compile-flags:--test --test-args --test-threads=1 --no-capture -Zunstable-options`, `//@ normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stderr: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[macro_export]`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 10 lines, read directly from the listed source file.
- Visible harness directives include `//@ check-pass`, `//@ compile-flags:--test --test-args --test-threads=1 --no-capture -Zunstable-options`, `//@ normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stderr: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
