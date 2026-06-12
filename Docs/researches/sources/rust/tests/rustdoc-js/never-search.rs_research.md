# Research: sources/rust/tests/rustdoc-js/never-search.rs

## Purpose
This Rust fixture builds the documented crate items searched by the paired rustdoc-js test for `never-search`. Its names, signatures, modules, macros, and re-exports are intentionally shaped to exercise rustdoc search indexing.

## Important APIs/Data Structures
- Declared Rust surface: function `loops`, function `returns`, function `impossible`, function `uninteresting`, function `box_impossible`, function `box_uninteresting`, struct `never`.
- Attributes that affect rustdoc/compiler behavior: `#[allow(nonstandard_style)]`.

## Control Flow
- The file is consumed by the relevant rustdoc test harness rather than by a runtime entry point; rustdoc item collection is the main flow.

## Dependencies
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[allow(nonstandard_style)]`.

## Integration Points
- Pairs with `sources/rust/tests/rustdoc-js/never-search.js` for expected search queries and result assertions.
- The public API shape is consumed through rustdoc-generated HTML/search-index artifacts, not by Rust callers.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 29 lines, read directly from the listed source file.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
