# Research: sources/rust/tests/rustdoc-js/macro-search.rs

## Purpose
This Rust fixture builds the documented crate items searched by the paired rustdoc-js test for `macro-search`. Its names, signatures, modules, macros, and re-exports are intentionally shaped to exercise rustdoc search indexing.

## Important APIs/Data Structures
- Declared Rust surface: function `abracadabra`, function `abracadabra_c`, macro `abracadabra`, macro `abracadabra_b`.
- Attributes that affect rustdoc/compiler behavior: `#[macro_export]`.

## Control Flow
- The file is consumed by the relevant rustdoc test harness rather than by a runtime entry point; rustdoc item collection is the main flow.

## Dependencies
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[macro_export]`.

## Integration Points
- The public API shape is consumed through rustdoc-generated HTML/search-index artifacts, not by Rust callers.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 10 lines, read directly from the listed source file.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
