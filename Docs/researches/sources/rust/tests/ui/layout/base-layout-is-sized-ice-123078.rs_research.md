# Research: sources/rust/tests/ui/layout/base-layout-is-sized-ice-123078.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: ICE !base.layout().is_sized() issue: rust-lang/rust#123078 It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include struct `S`, const `C`, const `_`, fn `main`.

Key declared items:
- `struct S`
- `const C`
- `const _`
- `fn main`

## Control Flow
The file is driven by free functions and item signatures; the UI harness compiles those items even when no runtime entry point is central. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation. The source contains 3 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `std::mem`
- `transmute`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 3 total; samples: `~^ ERROR the size for values of type `[u8]` cannot be known at compilation time`; `~^ ERROR the type `S` has an unknown layout`; `~| ERROR cannot transmute between types of different sizes, or dependently-sized types`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
