# Research: sources/rust-clippy/tests/ui/if_then_some_else_none_unfixable.rs

## Purpose
This UI test exercises `clippy::if_then_some_else_none`, `clippy::manual_is_multiple_of` coverage for if then some else none unfixable scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::if_then_some_else_none, clippy::manual_is_multiple_of
- Functions: pointer_unsized_coercion, reborrow_as_pin, do_something
- Structs: Foo
- Traits: Bar
- Impl blocks: Bar for Foo
- API families used: numeric casts/arithmetic

## Control Flow
- The file is organized around pointer_unsized_coercion, reborrow_as_pin, do_something, each acting as a compile-time fixture rather than a runtime unit test.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::if_then_some_else_none)]; #![allow(clippy::manual_is_multiple_of)]
- Imports: std::pin::Pin; std::ops::Rem

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::if_then_some_else_none, clippy::manual_is_multiple_of, allowing the harness to run the focused scenario without external setup.
- Module declarations such as issue15257 define local integration boundaries for item ordering and name resolution.

## Risks
- Marked as an unfixable UI case; suggestion applicability and span selection are intentionally fragile.

## Test/Build Signals
- Source size: 35 lines, 739 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::if_then_some_else_none)]; #![allow(clippy::manual_is_multiple_of)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
