# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/rvalue.rs

## Purpose
This file lowers MIR rvalues into either destination memory or SSA operands. It covers assignments, casts, unsizing, aggregates, repeats, references, raw pointers, binary/unary operations, discriminants, thread-local references, checked arithmetic, transmutes, and scalar range assumptions.

## Important APIs/data structures
The main APIs are `FunctionCx::codegen_rvalue`, `codegen_rvalue_operand`, `codegen_transmute`, `codegen_transmute_operand`, `cast_immediate`, `codegen_place_to_pointer`, `codegen_scalar_binop`, `codegen_wide_ptr_binop`, `codegen_scalar_checked_binop`, `transmute_scalar`, and `assume_scalar_range`. It uses `OperandRef`, `OperandValue`, `OperandRefBuilder`, `PlaceRef`, `PlaceValue`, MIR `Rvalue`/`CastKind`, and ABI `BackendRepr`/`Scalar`.

## Control flow
`codegen_rvalue` handles rvalues that naturally write to an existing destination, including normal uses, nontrivial unsized coercions, transmutes, repeats, and aggregate field stores. Other cases are delegated to `codegen_rvalue_operand`, then stored. `codegen_rvalue_operand` returns SSA-style operands for casts, references, raw pointers, arithmetic, discriminants, thread locals, ZST repeats, and aggregate immediates. Transmute paths first reject size or inhabitance mismatches as UB, then choose direct scalar/vector/pair conversion or a temporary memory round trip. Arithmetic dispatches between scalar immediate operations, wide pointer comparisons, and checked overflow intrinsics.

## Dependencies
The file depends on MIR and type APIs, `PointerCoercion`, ABI layouts, `base` helpers for unsizing and shift RHS validation, `MemFlags`, `BuilderMethods`, backend type queries, `PlaceRef` tag codegen, and target optimization level configuration.

## Integration points
`statement.rs` calls `codegen_rvalue` and `codegen_rvalue_operand` for assignments. `operand.rs` supplies load/store behavior and immediate/ref forms. `place.rs` supplies address and field/index projection. Backend builders implement every emitted operation, including casts, GEPs, memcpy/memset, calls, assumptions, and arithmetic.

## Risks
Scalar versus memory representation must match MIR aliasing semantics, especially for overlapping assignments. Pointer provenance casts are explicitly delicate. Transmute fallback through temporaries must preserve alignment and avoid padding/endianness mistakes. Range assumptions must not be emitted for invalid cases or unoptimized builds where they are skipped. Wide pointer ordering and equality semantics require comparing data and metadata consistently.

## Test/build signals
Useful signals are MIR codegen tests for casts, pointer metadata, unsizing, checked arithmetic, enum aggregates, ZST repeats, `MaybeUninit`/uninit constants, scalar range metadata, and backend IR tests for `assume`, `memset`, `ptrtoint`, `inttoptr`, and overflow intrinsics.
