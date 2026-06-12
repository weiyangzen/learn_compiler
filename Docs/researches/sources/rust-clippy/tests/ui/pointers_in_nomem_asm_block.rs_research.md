# Research: sources/rust-clippy/tests/ui/pointers_in_nomem_asm_block.rs

## Purpose
This file is a focused Rust Clippy UI test for the `pointers_in_nomem_asm_block` lint. It keeps a compact set of examples in `sources/rust-clippy/tests/ui/pointers_in_nomem_asm_block.rs` so the UI harness can verify which constructs should warn, which should be accepted, and where suggestions or diagnostic spans should attach. The source is 42 lines long and is best read as a regression fixture rather than as production code.

## Important APIs/data structures
Important local items detected in the file: `fn nomem_bad`, `fn nomem_good`, `fn nomem_bad2`, `fn nomem_fn`. Explicit implementation blocks detected: no explicit `impl` blocks detected. The test-relevant macro surface includes `asm`. Attributes and lint controls include `#![warn(clippy::pointers_in_nomem_asm_block)]`, `#![crate_type = "lib"]`, `#![no_std]`. These APIs and structures are intentionally small so the lint under test can see specific Rust syntax, type shapes, visibility, or trait behavior without unrelated application logic.

## Control flow
There is no ordinary runtime entry point in the source; compiletest builds the crate or auxiliary crate to exercise static lint behavior. Helper functions such as `nomem_bad`, `nomem_good`, `nomem_bad2`, `nomem_fn` isolate individual positive and negative cases. Macro invocations including `asm` are part of the tested syntax surface. Runtime side effects are secondary; the important control flow is how the compiler and Clippy walk expressions, patterns, items, and attributes to emit or suppress diagnostics.

## Dependencies
The source imports `use core::arch::asm;`. `#![no_std]` removes the standard library dependency and forces core-compatible lint handling.

## Integration points
The file integrates with the Clippy UI-test harness through its location under `sources/rust-clippy/tests/ui` and through any in-source compiletest directives or lint attributes. It is a standalone crate or auxiliary crate for the purposes of the test runner; other integration happens through compiler diagnostics, lint levels, macro expansion, type checking, and rustfix applicability rather than through a runtime API. When paired with the broader UI harness, this source path is the stable identifier used to map diagnostics and fixes back to the scenario.

## Risks
- The crate is `no_std`, so lint changes must not assume `std` paths or allocation-only APIs are available.
- Pointer examples intentionally sit near unsafe or raw-pointer APIs; type inference and constness preservation are key to avoiding false positives.

## Test/build signals
Compiletest directives present in the source: `//@ needs-asm-support`. The active Clippy lint configuration mentions `clippy::pointers_in_nomem_asm_block`. No build was run for this research pass; the signal is based on static inspection of the listed source file only.
