# Research: sources/rust/compiler/rustc_mir_transform/src/check_enums.rs

## Purpose
This UB-check pass inserts runtime checks around transmutes that construct enum values, focusing on places likely to expose invalid enum discriminants without instrumenting every possible enum operation.

## Important APIs/data structures
`CheckEnums` implements `crate::MirPass` and is enabled by `Session::ub_checks`. `EnumFinder` discovers `Rvalue::Cast(CastKind::Transmute, ..)` into enum ADTs. `EnumCheckType` distinguishes uninhabited, direct-tag, and niche-encoded enum checks. Helper functions build MIR using `SwitchInt`, `AssertKind::InvalidEnumConstruction`, `WrappingRange`, `TagEncoding`, `Variants`, and temporary `LocalDecl`s.

## Control flow
The pass first skips instrumentation if no panic implementation exists. It iterates blocks and statements in reverse so block splitting does not invalidate unprocessed locations. For each detected enum transmute, it splits the block at the statement and inserts one of three checks: a direct discriminant switch over valid discriminants, an unconditional failing assert for inhabited values transmuted into uninhabited enums, or a wrapping-range check for niche encodings. It handles zero-sized discriminant operands by issuing a delayed bug and simply reconnecting control flow.

## Dependencies
It depends on MIR visitor APIs, layout computation under the current typing environment, ABI layout types (`Variants`, `TagEncoding`, `Scalar`, `WrappingRange`, `Size`), language item lookup for panic availability, and MIR assertion lowering.

## Integration points
The pass is part of runtime UB checking and inserts panics that must be nounwind (`UnwindAction::Unreachable`). It complements Miri-like validity checking but chooses a narrower set of high-value MIR sites. Its helpers are structurally similar to pointer-check block splitting but specialized for enum layout.

## Risks
Enum layouts are target- and type-dependent, so layout query failures are treated as no-op. Niche extraction uses byte-array transmute and subslice projection when the discriminant is narrower than the operand, which is sensitive to offsets and sizes. Direct discriminant masking must truncate values correctly for small integer tag types.

## Test/build signals
Tests should exercise transmute into direct-tag enums, niche-optimized enums such as options over references/nonzero values, empty enums, invalid discriminants, valid discriminants, large and small tag sizes, and builds without a panic implementation. MIR validation should verify split blocks, temporary types, and nounwind assertion terminators.
