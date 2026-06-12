# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/operand.rs

## Purpose

`operand.rs` represents and lowers MIR operands as backend SSA-style values. It handles constants, moves/copies, local consumption, scalar and scalar-pair representation, discriminant extraction, operand construction from fields, storing operands to places, and optional move/copy profiling annotations.

## Important APIs and data structures

- `OperandValue` is the core value representation: `Ref`, `Immediate`, `Pair`, or `ZeroSized`.
- `OperandRef` pairs an `OperandValue` with `TyAndLayout` and optional move/copy annotation instance.
- `OperandRef::from_const` and `from_const_alloc` convert interpreted constants and allocations into operand values.
- `OperandRef::deref`, `extract_field`, `codegen_get_discr`, `immediate_or_packed_pair`, and `from_immediate_or_packed_pair` provide layout-aware operations.
- `OperandRefBuilder` and `OperandValueBuilder` build immediate operands field-by-field for non-memory ABI values.
- `OperandValue::store_with_flags` stores operand values into `PlaceRef` destinations with normal, volatile, unaligned volatile, or non-temporal flags.
- `FunctionCx::codegen_operand`, `codegen_consume`, and `maybe_codegen_consume_direct` lower MIR operands and local uses.
- `move_copy_annotation_instance` resolves compiler move/copy lang items for large memory-backed moves/copies when enabled.

## Control flow

`codegen_operand` matches MIR operands. Moves and copies compute an optional annotation instance, consume the place through `codegen_consume`, and attach the annotation. Runtime checks produce an immediate bool. Constants use the SIMD immediate-vector fast path when applicable, otherwise `constant.rs` evaluation.

`codegen_consume` first handles ZSTs without memory access. It then asks `maybe_codegen_consume_direct` whether the local is already an operand and whether the projection can be represented directly through field extraction or single-variant downcast. If not, it lowers the place and asks the backend to load an operand from memory.

`OperandRef::from_const` handles scalar, ZST, slice, and indirect constants. Indirect constants can be read as scalar/scalar-pair when fully initialized and layout-compatible; otherwise codegen creates a static address and loads from a place.

`codegen_get_discr` returns discriminants for uninhabited, single-variant, direct-tag, and niche-encoded layouts. Niche decoding emits comparisons, arithmetic, selects, and optimizer assumptions when profitable.

`OperandRefBuilder` starts from layout ABI shape, accepts field insertions, transmutes scalar representations when necessary, and finalizes missing uninit-valid fields as undef values.

## Dependencies

The file depends on `rustc_abi` layout/variant/tag metadata, MIR constants and operands, type layout APIs, `PlaceRef`/`PlaceValue`, `LocalRef`, `transmute_scalar`, backend traits, `MemFlags`, debug options, move/copy lang items, and target optimization settings.

## Integration points

- Used by `block.rs` for operands in branches, calls, returns, asserts, drops, and inline asm.
- Used by `intrinsic.rs` for intrinsic arguments and stores.
- Used by `constant.rs` to construct operands from evaluated constants.
- Used by `debuginfo.rs` for variable spilling and value representation.
- Works with `place.rs` and `rvalue.rs` to move between addressable places and immediate SSA values.

## Risks

- `OperandValue` variants must match layout/backend representation exactly; violating this invariant can produce malformed IR.
- Constant allocation scalar reads must not treat partially initialized memory as a scalar.
- Discriminant and niche decoding is subtle and target-layout dependent.
- Direct consumption only supports projections allowed by local analysis; unsupported projections must fall back to place loads.
- Move/copy annotations should only be created for debuginfo-enabled, sufficiently large, memory-backed operations to avoid noise and overhead.

## Test/build signals

Relevant signals include codegen tests for constants, scalar pairs, enums with niche layouts, discriminant reads, ZSTs, SIMD vector constants, moves/copies, volatile and non-temporal stores, and debuginfo move annotations. LLVM IR verification and full compiler tests catch representation invariant regressions.
