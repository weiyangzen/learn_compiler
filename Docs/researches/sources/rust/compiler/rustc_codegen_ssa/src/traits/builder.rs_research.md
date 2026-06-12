# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/builder.rs

## Purpose
This file defines the core IR builder abstraction used by shared SSA codegen. It specifies blocks, control flow, arithmetic, casts, memory operations, calls, exception handling, atomics, lifetime markers, assumptions, and typed copy/swap defaults.

## Important APIs/data structures
`OverflowOp` identifies checked arithmetic operations. `BuilderMethods<'a, 'tcx>` is the central trait, extending layout, ABI, coverage, debug, intrinsic, asm, static, and backend context traits. It includes block construction/switching, terminators, constant/type access through the context, scalar operations, pointer arithmetic, `assume_integer_range`, `assume_nonnull`, load/store/memcpy/memmove/memset hooks, `typed_place_copy`, `typed_place_swap`, EH pad APIs, atomics, lifetime markers, `call`, `tail_call`, and cleanup callsite attributes.

## Control flow
Shared codegen creates a builder for a basic block, switches blocks as MIR control flow is lowered, emits expressions through arithmetic/cast APIs, emits memory operations through typed or raw copy paths, and emits calls with optional ABI/attribute metadata. Default helpers layer common behavior over primitive backend hooks, such as pointer addition over GEP, float-to-int casts over saturating or raw conversion, integer range assumptions over compare plus assume, and typed copy over memcpy or load/store.

## Dependencies
Dependencies include MIR types, `TyAndLayout`, `FnAbi`, codegen attributes, atomic ordering, spans, ABI/layout traits, coverage/debug/asm/intrinsic/static traits, `MemFlags`, predicates, type kinds, operand/place representations, and optimization level.

## Integration points
Nearly every codegen file is generic over `BuilderMethods`. `place.rs`, `rvalue.rs`, and `statement.rs` use it directly for all emitted backend operations. Backend implementations map these hooks to LLVM, GCC, or another IR.

## Risks
Default implementations encode semantic assumptions that backend implementations must preserve. Typed copy must reject unsized direct copies and respect nontemporal flags. `three_way_compare` differs by optimization level. Call metadata is advisory for optimization/security features, not ABI correctness. EH hooks vary by target exception model.

## Test/build signals
Signals include backend trait implementation builds, MIR codegen tests for all arithmetic/cast/memory forms, atomic tests, EH/unwind tests, lifetime intrinsic tests, call ABI tests, and optimized versus unoptimized IR comparisons.
