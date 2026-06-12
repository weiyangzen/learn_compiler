# Research: sources/rust-clippy/tests/ui/ptr_offset_by_literal.rs

## Purpose
This file is a focused Rust Clippy UI test for the lint set `ptr_offset_by_literal`, `inconsistent_digit_grouping`, `byte_char_slices`. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/ptr_offset_by_literal.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 50 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn main`, `const CONST`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes `offs`. Attributes and lint controls include `#![warn(clippy::ptr_offset_by_literal)]`, `#![allow(clippy::inconsistent_digit_grouping, clippy::byte_char_slices)]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
The `main` function is the primary entry point and groups the lint-triggering examples for compiletest analysis. Named items `const CONST` provide the data shapes, trait impls, modules, or constants needed by the lint scenario. Macro invocations including `offs` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source has no explicit `use` imports; it relies on the prelude, fully qualified paths, local items, or crate attributes.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- Pointer examples intentionally sit near unsafe or raw-pointer APIs; type inference and constness preservation are key to avoiding false positives.

## Test/build signals
No `//@` directives are present, so the default Clippy UI-test mode and crate attributes define the expected behavior. The active Clippy lint configuration mentions `clippy::ptr_offset_by_literal`, `clippy::inconsistent_digit_grouping`, `clippy::byte_char_slices`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
