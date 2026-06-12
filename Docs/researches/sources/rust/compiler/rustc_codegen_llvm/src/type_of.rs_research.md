# Research: sources/rust/compiler/rustc_codegen_llvm/src/type_of.rs

## Purpose

`type_of.rs` lowers rustc `TyAndLayout` values into LLVM storage and immediate types. It handles scalar, scalar-pair, SIMD, scalable SIMD, aggregate, union, array, padding, named struct, unsized, and variant-specific layouts while caching lowered LLVM types.

## Important APIs and Data Structures

- `uncached_llvm_type` constructs LLVM types when cache lookup misses.
- `struct_llfields` converts arbitrary field layouts into LLVM field types plus explicit padding fillers and a packed flag.
- `CodegenCx::{align_of,size_of,size_and_align_of,spanned_size_and_align_of}` expose layout queries.
- `LayoutLlvmExt` provides `is_llvm_immediate`, `is_llvm_scalar_pair`, `llvm_type`, `immediate_llvm_type`, `scalar_llvm_type_at`, and `scalar_pair_element_llvm_type`.

## Control Flow

Lowering first special-cases scalar and SIMD representations. For aggregate memory layouts, it optionally creates readable named LLVM structs when names are retained, then lowers primitive/union layouts as padding-only structs, arrays as LLVM arrays, and arbitrary fields through `struct_llfields`. Named arbitrary structs are inserted into the cache before their body is filled to support recursive references.

`llvm_type` checks scalar and aggregate caches, erases/anonymizes regions so lifetime-only type differences share LLVM types, then inserts the result and resolves any deferred named-struct body. `immediate_llvm_type` changes bool scalars to `i1` and scalar pairs to a no-padding two-field struct.

## Dependencies

The file depends on `rustc_abi` layouts, primitives, field shapes, backend representations, variants, `rustc_middle` type/layout APIs, type printing helpers, spans, tracing, and local LLVM type/context helpers.

## Integration Points

ABI lowering, loads/stores, alloca creation, constants, function signatures, varargs, and backend trait implementations all rely on `LayoutLlvmExt`. Its output must match `rustc_abi` layout decisions and the codegen-SSA expectation that memory types and immediate types can intentionally differ.

## Risks

Padding and packing calculations are correctness-critical. Miscomputed offsets or alignments corrupt stored aggregate layout. Named type caching must avoid producing distinct LLVM types for region-only differences while still respecting enum variants. Bool immediates use `i1`, but memory uses integer storage types, so mismatches can trigger LLVM bugs or bad loads/stores. Scalable vector tuple field count is bounded and panics above supported sizes.

## Test and Build Signals

Signals include layout ABI tests, codegen tests for `repr(C)`, packed structs, enums, unions, DST tails, transparent wrappers, bools, scalar pairs, SIMD/scalable vectors, and LLVM verifier checks. Debug IR with type names is also useful when `fewer_names` is disabled.
