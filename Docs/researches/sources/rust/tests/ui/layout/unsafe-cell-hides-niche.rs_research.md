# Research: sources/rust/tests/ui/layout/unsafe-cell-hides-niche.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: For rust-lang/rust#68303: the contents of `UnsafeCell<T>` cannot participate in the niche-optimization for enum discriminants. This test checks that an `Option<UnsafeCell<NonZero<u32>>>` has the same

## Important APIs/Data Structures
Top-level declarations include struct `Wrapper`, struct `Transparent`, struct `NoNiche`, struct `Size`, const `_`, const `_`, const `PTR_SIZE`, trait `Trait`, struct `Vec4`. Representation attributes present: `repr(transparent)`, `repr(simd)`. Relevant crate/item attributes include `feature(repr_simd)`, `repr(transparent)`, `repr(simd)`. Macro definitions or invocations are part of the public test surface for expansion or parsing.

Key declared items:
- `struct Wrapper`
- `struct Transparent`
- `struct NoNiche`
- `struct Size`
- `const _`
- `const _`
- `const PTR_SIZE`
- `trait Trait`
- `struct Vec4`

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation.

## Dependencies
- `use std::cell::{UnsafeCell, RefCell, Cell}`
- `use std::mem::size_of`
- `use std::num::NonZero`
- `use std::sync::{Mutex, RwLock}`
- `feature repr_simd`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
