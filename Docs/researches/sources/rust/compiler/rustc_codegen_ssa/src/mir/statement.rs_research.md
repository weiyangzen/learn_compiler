# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/statement.rs

## Purpose
This file lowers MIR statements in a function body. It handles assignments, discriminant writes, storage lifetime markers, coverage markers, non-diverging intrinsics, debug info side effects, and no-op statement categories.

## Important APIs/data structures
The central API is `FunctionCx::codegen_statement`. Supporting APIs are `codegen_stmt_debuginfo` and `codegen_stmt_debuginfos`. It consumes MIR `StatementKind`, `StmtDebugInfo`, `NonDivergingIntrinsic`, `CopyNonOverlapping`, and local codegen state represented by `LocalRef`.

## Control flow
Each statement first emits statement debug info and sets the current debug location. Assignments to locals dispatch based on whether the local is a memory place, unsized place, pending SSA operand, or existing operand. Non-local destinations are lowered through `codegen_place`. `SetDiscriminant`, `StorageLive`, and `StorageDead` call place helpers. Coverage delegates to backend coverage hooks. `Assume` lowers to a backend assumption. `CopyNonOverlapping` computes byte count from pointee layout and emits memcpy. Debug-info statements either map an addressable place to a local or poison the local when the address cannot be represented.

## Dependencies
This file depends on `FunctionCx`, `LocalRef`, MIR statement definitions, `ty::RawPtr` layout, backend builder methods, place and operand lowering, coverage and debug trait methods, and `MemFlags`.

## Integration points
It is the statement-level dispatcher used by MIR function codegen. It integrates with `rvalue.rs` for assignment RHS handling, `place.rs` for destination and debug location projection, backend debug info methods, and coverage instrumentation.

## Risks
SSA locals can only be assigned once except for ZST handling, so incorrect `LocalRef` transitions can ICE or miscompile. Dynamic alloca for unsized reassignment is intentionally unsupported. Debug-info address projection deliberately filters unsupported projections; relaxing this carelessly could produce invalid debug metadata. `CopyNonOverlapping` assumes raw pointers and correct pointee layout.

## Test/build signals
Signals include MIR codegen tests for local assignment forms, debuginfo tests for reference assignments and optimized-out locals, coverage tests, intrinsic lowering tests for `assume` and `copy_nonoverlapping`, and backend assertions around storage lifetime markers.
