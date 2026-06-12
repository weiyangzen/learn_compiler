# Research: sources/rust/tests/rustdoc-ui/doctest/force-merge-fail.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI doctest behavior for force merge fail. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.
Doc comments in the fixture include: These two doctests will fail to force-merge, and should give a hard error as a result.; ```; #![deny(clashing_extern_declarations)].

## Important APIs/Data Structures
- Declared Rust surface: struct `Foo`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.
- For doctest fixtures, rustdoc extracts code blocks from documentation comments, synthesizes test crates, and either compiles, runs, merges, or rejects them according to the directives.
- This file intentionally exercises an error path, so successful testing means the expected diagnostic is emitted rather than ordinary documentation succeeding.

## Dependencies
- Compiletest directives: `//@ edition: 2018`, `//@ compile-flags: --test --test-args=--test-threads=1 --merge-doctests=yes -Z unstable-options`, `//@ normalize-stderr: ".*doctest_bundle_2018.rs:\d+:\d+" -> "doctest_bundle_2018.rs:$$LINE:$$COL"`, `//~? ERROR failed to merge doctests`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- The intended failure mode must stay precise; broad diagnostic changes may require expectation updates outside this source file.

## Test/Build Signals
- File size signal: 18 lines, read directly from the listed source file.
- Visible harness directives include `//@ edition: 2018`, `//@ compile-flags: --test --test-args=--test-threads=1 --merge-doctests=yes -Z unstable-options`, `//@ normalize-stderr: ".*doctest_bundle_2018.rs:\d+:\d+" -> "doctest_bundle_2018.rs:$$LINE:$$COL"`, `//~? ERROR failed to merge doctests`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
