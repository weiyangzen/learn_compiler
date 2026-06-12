# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/macros.rs

## Purpose

`macros.rs` defines small x86_64 utility macros shared by architecture intrinsic modules.

## Important APIs/Data Structures

Important macros are `static_assert_rounding!`, `static_assert_sae!`, and `vps!`. The first two validate const-generic immediate values at compile time; `vps!` formats memory operands for inline assembly with pointer-width-specific register names.

## Control Flow

The assertion macros expand to `static_assert!` predicates for allowed rounding or SAE immediate constants. `vps!` expands to an instruction string using `{p:e}` on 32-bit pointer-width targets and `{p}` on 64-bit targets.

## Dependencies

Dependencies are the crate-level `static_assert!` macro, pointer-width cfgs, and downstream inline assembly sites such as SSE2 non-temporal stores.

## Integration Points

The file is imported with `#[macro_use]` by `x86_64/mod.rs`, making these macros available to all sibling x86_64 modules.

## Risks

Risks are mostly compile-time compatibility risks: allowed immediate sets must match Intel encodings, and assembly string formatting must remain valid for x32 and x86_64 targets.

## Test/Build Signals

Build signals are successful macro expansion in modules such as `avx512fp16.rs` and `sse2.rs`; failures generally appear as const-eval errors or assembler operand formatting errors.
