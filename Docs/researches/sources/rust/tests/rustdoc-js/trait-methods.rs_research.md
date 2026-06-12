# Research: sources/rust/tests/rustdoc-js/trait-methods.rs

## Purpose
This Rust fixture builds the documented crate items searched by the paired rustdoc-js test for `trait-methods`. Its names, signatures, modules, macros, and re-exports are intentionally shaped to exercise rustdoc search indexing.

## Important APIs/Data Structures
- Declared Rust surface: function `next`, struct `Empty`, struct `Void`, trait `MyTrait`, type alias `Item`, impl block for `MyTrait for Empty`, impl block for `MyTrait for Void`.

## Control Flow
- The file is consumed by the relevant rustdoc test harness rather than by a runtime entry point; rustdoc item collection is the main flow.

## Dependencies
- No external crate dependencies are visible in the listed file; behavior depends primarily on rustdoc and compiletest handling of the local items.

## Integration Points
- Pairs with `sources/rust/tests/rustdoc-js/trait-methods.js` for expected search queries and result assertions.
- The public API shape is consumed through rustdoc-generated HTML/search-index artifacts, not by Rust callers.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 22 lines, read directly from the listed source file.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
