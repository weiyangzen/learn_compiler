# Research: sources/rust/compiler/rustc_codegen_cranelift/src/analyze.rs

## Purpose
This module performs a narrow SSA suitability analysis for MIR locals. It marks locals as potentially representable as Cranelift variables unless their address is taken, which forces stack storage.

## Important APIs and Data Structures
- `SsaKind` has `MaybeSsa` and `NotSsa` variants.
- `SsaKind::is_ssa` combines the analysis result with type support checks from `FunctionCx::clif_type` and `clif_pair_type`.
- `analyze` returns an `IndexVec<Local, SsaKind>` aligned with MIR local declarations.

## Control Flow
The analysis initializes every local as `MaybeSsa`. It scans all MIR statements in all basic blocks. If an assignment creates a reference or raw pointer to a place, the local of that place is marked `NotSsa` because its address is observable. Later, `is_ssa` only approves locals whose type can be stored as a scalar or scalar pair in Cranelift.

## Dependencies
The file depends on MIR statement and rvalue kinds, `rustc_index::IndexVec`, and `FunctionCx` type classification helpers from the prelude.

## Integration Points
`abi::codegen_fn_prelude` calls `analyze` before constructing local places. The resulting SSA decisions determine whether locals are represented as Cranelift variables or stack slots, affecting nearly all later place/value codegen.

## Risks
This is intentionally conservative but still relies on correctly detecting address-taken locals. Missing a case where a local's address escapes could produce invalid SSA storage. Over-marking locals as `NotSsa` is safer but can reduce code quality. Type support checks prevent unsupported aggregate SSA storage.

## Test/Build Signals
Tests with references to locals, raw pointer creation, scalar locals, scalar-pair locals, and address-taken temporaries exercise this logic. Miscompiles involving mutations through references or invalid loads from locals are likely symptoms.
