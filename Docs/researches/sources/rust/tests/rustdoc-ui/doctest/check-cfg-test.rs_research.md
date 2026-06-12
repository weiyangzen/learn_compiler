# Research: sources/rust/tests/rustdoc-ui/doctest/check-cfg-test.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI doctest behavior for check cfg test. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.
Doc comments in the fixture include: The doctest will produce a warning because feature invalid is unexpected; ```; #[cfg(feature = "invalid")].

## Important APIs/Data Structures
- Declared Rust surface: struct `Foo`.
- Attributes that affect rustdoc/compiler behavior: `#[cfg(feature = "invalid")]`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.
- For doctest fixtures, rustdoc extracts code blocks from documentation comments, synthesizes test crates, and either compiles, runs, merges, or rejects them according to the directives.

## Dependencies
- Compiletest directives: `//@ check-pass`, `//@ compile-flags: --test --no-capture --check-cfg=cfg(feature,values("test")) -Z unstable-options`, `//@ normalize-stderr: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[cfg(feature = "invalid")]`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 12 lines, read directly from the listed source file.
- Visible harness directives include `//@ check-pass`, `//@ compile-flags: --test --no-capture --check-cfg=cfg(feature,values("test")) -Z unstable-options`, `//@ normalize-stderr: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
