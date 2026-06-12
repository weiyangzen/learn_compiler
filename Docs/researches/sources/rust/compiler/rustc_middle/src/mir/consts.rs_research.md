# Research: sources/rust/compiler/rustc_middle/src/mir/consts.rs

## Purpose
This file defines MIR constant representations, evaluated constant values, conversions to scalar/bits/bool forms, constant evaluation helpers, and caller-location constant construction.

## Important APIs/Data Structures
`ConstAlloc<'tcx>` points to an evaluated allocation by `AllocId` plus type. `ConstValue` represents scalar, zero-sized, slice, and indirect constant values. `Const<'tcx>` distinguishes type-system constants, unevaluated MIR constants, and already evaluated values. `UnevaluatedConst<'tcx>` stores a constant `DefId`, generic args, and optional promoted index. Methods expose scalar extraction, bit extraction, evaluation, constructors, and display formatting.

## Control Flow
`ConstValue` helpers return `None` for non-scalar forms, decode slice bytes for diagnostics by following slice or indirect wide-pointer layouts, and detect fully uninitialized indirect allocations. `Const::ty` handles type-system value constants specially to avoid invalid outer types. `Const::eval` rejects too-generic type constants, converts valtrees, reports unevaluated `ty::Const` bugs, resolves unevaluated MIR constants through `tcx.const_eval_resolve`, or returns stored values. `try_eval_*` helpers evaluate only when needed and avoid evaluating type-system constants where normalization handles them.

## Dependencies
The file depends on ABI size/layout, MIR interpreter allocation/scalar types, `TyCtxt`, `ty::Const`, `ConstKind`, generic args, promoted constants, pretty printing, spans, and path remapping for caller location.

## Integration Points
MIR building, const evaluation, pattern matching, diagnostics, codegen, and type normalization all consume these constant forms. `span_as_caller_location` integrates `#[track_caller]` caller-location construction with source maps.

## Risks
Confusing `Const::Ty` with `Const::Unevaluated` can lose padding or pointer data because type-system constants flow through valtrees. Diagnostic byte extraction intentionally bypasses interpreter safety checks and must not affect execution. Layout-dependent bit extraction can fail for invalid or generic types. `eval_bits` and `eval_target_usize` panic via `bug!` if misused.

## Test/Build Signals
Const-eval, generic const expression, valtree conversion, slice constant, caller-location, uninitialized allocation, scalar conversion, and display tests validate behavior. The `ConstValue` size assertion on 64-bit targets is a build-time layout signal.
