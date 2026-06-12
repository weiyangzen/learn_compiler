# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/intrinsic.rs

## Purpose
This file defines backend hooks for intrinsic call emission and retag instrumentation.

## Important APIs/data structures
`IntrinsicCallBuilderMethods<'tcx>` exposes `codegen_intrinsic_call`, `codegen_llvm_intrinsic_call`, `abort`, `assume`, `expect`, `type_checked_load`, `va_start`, `va_end`, `retag_mem`, and `retag_reg`. It depends on `ty::Instance`, `Span`, `RetagInfo`, `OperandRef`, `PlaceRef`, and `BackendTypes`.

## Control flow
Shared call/intrinsic lowering prepares typed operands and destination places, then dispatches to backend-specific intrinsic handling. `codegen_intrinsic_call` may return another instance so the default intrinsic body is called instead. Other hooks emit low-level assumptions, aborts, branch expectation values, C-variadic `va_start`/`va_end`, type-checked vtable loads, and retag instrumentation.

## Dependencies
The trait depends on type context data, spans for diagnostics/source mapping, and MIR operand/place representations.

## Integration points
`BuilderMethods` inherits this trait, so MIR terminator and intrinsic lowering can call backend-specific implementations. Backend code can replace selected intrinsics and integrate with sanitizer or aliasing instrumentation.

## Risks
Intrinsic semantics are often target- or backend-specific. Incorrect destination handling can break ABI lowering. Retag behavior must align with the compiler's aliasing/provenance model when enabled.

## Test/build signals
Signals include intrinsic codegen tests, SIMD/atomic/math intrinsic tests, sanitizer/Miri-retag related tests where applicable, and backend replaced-intrinsic coverage.
