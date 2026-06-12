# Research: sources/rust/tests/incremental/lint-unused-features.rs

## Purpose
Used language features Used library features

## Important APIs/Data Structures
- `fn use_decl_macro`
- `fn use_rustc_attrs`
- `fn use_error_iter`
- `fn use_allocator_api`
- `fn main`

## Control Flow
- `cfg` appears 2 times
- `for` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use std::alloc::Global`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: rpass bfail`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Failing revisions make diagnostic text and error span comments part of the test contract.
- Strict lint levels intentionally convert unused attributes or features into failures.

## Test/Build Signals
- directive `revisions: rpass bfail`
- directive `ignore-backends: gcc`
- feature gates: `decl_macro`, `error_iter`
- expected diagnostics: `feature `error_iter` is declared but not used`; `feature `allocator_api` is declared but not used`

