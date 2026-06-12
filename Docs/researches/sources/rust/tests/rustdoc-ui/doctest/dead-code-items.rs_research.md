# Research: sources/rust/tests/rustdoc-ui/doctest/dead-code-items.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI doctest behavior for dead code items. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.
Doc comments in the fixture include: Example; ```rust,no_run; trait OnlyWarning { fn no_deny_warnings(); }.

## Important APIs/Data Structures
- Declared Rust surface: function `method`, function `my_trait_fn`, struct `A`, enum `Enum`, union `U`, trait `MyTrait`, static/const `S`, static/const `C`, impl block for `A`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(test(attr(allow(dead_code))))]`, `#[doc(test(attr(deny(dead_code))))]`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.
- For doctest fixtures, rustdoc extracts code blocks from documentation comments, synthesizes test crates, and either compiles, runs, merges, or rejects them according to the directives.

## Dependencies
- Compiletest directives: `//@ edition: 2024`, `//@ compile-flags:--test --test-args=--test-threads=1`, `//@ normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`, `//@ normalize-stdout: "ran in \d+\.\d+s" -> "ran in $$TIME"`, `//@ normalize-stdout: "compilation took \d+\.\d+s" -> "compilation took $$TIME"`, `//@ failure-status: 101`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(test(attr(allow(dead_code))))]`, `#[doc(test(attr(deny(dead_code))))]`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 118 lines, read directly from the listed source file.
- Visible harness directives include `//@ edition: 2024`, `//@ compile-flags:--test --test-args=--test-threads=1`, `//@ normalize-stdout: "tests/rustdoc-ui/doctest" -> "$$DIR"`, `//@ normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`, `//@ normalize-stdout: "ran in \d+\.\d+s" -> "ran in $$TIME"`, `//@ normalize-stdout: "compilation took \d+\.\d+s" -> "compilation took $$TIME"`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
