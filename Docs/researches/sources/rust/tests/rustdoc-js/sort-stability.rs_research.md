# Research: sources/rust/tests/rustdoc-js/sort-stability.rs

## Purpose
This Rust fixture builds the documented crate items searched by the paired rustdoc-js test for `sort-stability`. Its names, signatures, modules, macros, and re-exports are intentionally shaped to exercise rustdoc search indexing.
Doc comments in the fixture include: Old, stable foo; New, unstable foo.

## Important APIs/Data Structures
- Declared Rust surface: function `foo`, module `old`, module `new`.
- Attributes that affect rustdoc/compiler behavior: `#[stable(feature = "old_foo", since = "1.0.1")]`, `#[unstable(feature = "new_foo", issue = "none")]`.

## Control Flow
- The file is consumed by the relevant rustdoc test harness rather than by a runtime entry point; rustdoc item collection is the main flow.

## Dependencies
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[stable(feature = "old_foo", since = "1.0.1")]`, `#[unstable(feature = "new_foo", issue = "none")]`.

## Integration Points
- Pairs with `sources/rust/tests/rustdoc-js/sort-stability.js` for expected search queries and result assertions.
- The public API shape is consumed through rustdoc-generated HTML/search-index artifacts, not by Rust callers.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 16 lines, read directly from the listed source file.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
