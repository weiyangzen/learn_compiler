# Research: sources/rust/compiler/rustc_mir_transform/src/trivial_const.rs

## Purpose
This file recognizes constants whose value can be determined cheaply from simple built MIR without running the normal const-evaluation path. It supports literal-return constants and constants that directly reference another trivial const.

## Important APIs and Data Structures
`trivial_const` is the main generic helper. It accepts a `TyCtxt`, a `LocalDefId`, and a lazy body provider, returning `Option<(ConstValue, Ty<'tcx>)>`. `trivial_const_provider` wires the helper into the query system by passing `tcx.mir_built(def).borrow()`.

The recognized MIR shape is one basic block, one assignment to `RETURN_PLACE`, and a `Return` terminator. The assignment must be `Rvalue::Use(Operand::Constant(...))`.

## Control Flow
The function first filters to const-like definitions: associated consts, free consts, and anonymous consts. It rejects constants defining opaque types or whose body has opaque types. It then validates the single-block/single-statement/return structure and confirms that the assigned place is `_0`.

For constant operands, `Const::Val` succeeds directly. `Const::Unevaluated` succeeds only with empty generic args and delegates to `tcx.trivial_const(def)`. `Const::Ty` is rejected.

## Dependencies
The file depends on HIR `DefKind`, MIR `Body`, `Place`, `Rvalue`, `Operand`, `Const`, `UnevaluatedConst`, and type visitation for opaque-type detection. It uses `TyCtxt` query APIs such as `def_kind`, `opaque_types_defined_by`, `mir_built`, and `trivial_const`.

## Integration Points
The provider supplies a fast path for compiler queries needing trivial const values. It interacts with MIR construction, and comments note a mutual fast-path relationship: `mir_built` can itself use trivial-const detection, so the helper is written to be lazy about fetching the body.

## Risks
The recognizer is intentionally narrow; adding new accepted MIR shapes risks admitting operations that can panic, call, or fail evaluation. Recursive trivial-const references depend on query cycle handling. Opaque types are rejected because their presence complicates cheap value determination.

## Test and Build Signals
Tests should cover literal constants, constants that reference other trivial constants, associated and anonymous consts, generic/opaque cases, and nontrivial MIR with extra blocks or statements. Build signals include query correctness and avoiding const-eval ICEs from incorrectly accepted constants.
