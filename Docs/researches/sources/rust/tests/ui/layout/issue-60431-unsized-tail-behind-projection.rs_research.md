# Research: sources/rust/tests/ui/layout/issue-60431-unsized-tail-behind-projection.rs
## Purpose
This Rust UI test exercises compiler type layout computation, including size, alignment, offsets, niches, unsized tails, or ICE regression behavior. The file comment notes: rust-lang/rust#60431: This is a scenario where to determine the size of `&Ref<Obstack>`, we need to know the concrete type of the last field in `Ref<Obstack>` (i.e. its "struct tail"), and determining that concrete type

## Important APIs/Data Structures
Top-level declarations include trait `Arena`, type `Dyn`, struct `DynRef`, struct `Ref`, struct `Obstack`, impl `Arena`, type `Dyn`, fn `main`.

Key declared items:
- `trait Arena`
- `type Dyn`
- `struct DynRef`
- `struct Ref`
- `struct Obstack`
- `impl Arena`
- `type Dyn`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Control flow is secondary to compile-time layout queries such as `size_of`, `align_of`, enum representation selection, unsizing coercions, or transmute validation.

## Dependencies
- `use std::mem`
- `size_of`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to rustc layout, ABI classification, validity checking, const evaluation, and MIR/LLVM codegen paths.

## Risks
- target pointer width, ABI, niche selection, and unsized-tail rules can affect expected layout results.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
