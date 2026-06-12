# Research: sources/rust/tests/rustdoc-ui/deprecated-attrs.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI diagnostic behavior for deprecated attrs. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.

## Important APIs/Data Structures
- The file is primarily declarative test input; its important structure is the set of local items/directives that rustdoc consumes.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.
- This file intentionally exercises an error path, so successful testing means the expected diagnostic is emitted rather than ordinary documentation succeeding.

## Dependencies
- Compiletest directives: `//@ compile-flags: --passes unknown-pass`, `//~^ NOTE`, `//~^ ERROR unknown `doc` attribute `no_default_passes``, `//~| NOTE no longer functions`, `//~| NOTE see issue #44136`, `//~| NOTE `doc(no_default_passes)` is now a no-op`, `//~^ ERROR unknown `doc` attribute `passes``, `//~| NOTE `doc(passes)` is now a no-op`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- The intended failure mode must stay precise; broad diagnostic changes may require expectation updates outside this source file.

## Test/Build Signals
- File size signal: 24 lines, read directly from the listed source file.
- Visible harness directives include `//@ compile-flags: --passes unknown-pass`, `//~^ NOTE`, `//~^ ERROR unknown `doc` attribute `no_default_passes``, `//~| NOTE no longer functions`, `//~| NOTE see issue #44136`, `//~| NOTE `doc(no_default_passes)` is now a no-op`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
