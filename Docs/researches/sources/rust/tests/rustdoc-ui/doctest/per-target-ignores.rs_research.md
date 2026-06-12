# Research: sources/rust/tests/rustdoc-ui/doctest/per-target-ignores.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI doctest behavior for per target ignores. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.
Doc comments in the fixture include: ```ignore-x86_64; assert!(cfg!(not(target_arch = "x86_64")));; ```.

## Important APIs/Data Structures
- Declared Rust surface: function `foo`, function `main`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.
- For doctest fixtures, rustdoc extracts code blocks from documentation comments, synthesizes test crates, and either compiles, runs, merges, or rejects them according to the directives.

## Dependencies
- Compiletest directives: `//@ only-aarch64`, `//@ compile-flags:--test`, `//@ normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`, `//@ check-pass`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 14 lines, read directly from the listed source file.
- Visible harness directives include `//@ only-aarch64`, `//@ compile-flags:--test`, `//@ normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`, `//@ check-pass`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
