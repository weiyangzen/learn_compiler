# Research: sources/rust/compiler/rustc_codegen_gcc/src/int.rs

## Purpose

`int.rs` implements integer operations for the GCC backend, especially targets where libgccjit lacks native support for Rust integer widths such as 128-bit integers. It provides arithmetic, bitwise, shifts, comparisons, byte swaps, overflow operations, integer constants, and integer/float casts.

## Important APIs/Data Structures

- `Builder` integer helpers: `gcc_add`, `gcc_sub`, `gcc_mul`, `gcc_sdiv`, `gcc_udiv`, `gcc_srem`, `gcc_urem`, `gcc_shl`, `gcc_lshr`, `gcc_not`, `gcc_neg`, `gcc_and`, `gcc_xor`, `gcc_icmp`, `gcc_bswap`, `gcc_checked_binop`, and `operation_with_overflow`.
- Internal operation helpers: `additive_operation`, `multiplicative_operation`.
- `CodegenCx` helpers: `gcc_int`, `gcc_uint`, `gcc_uint_big`, `gcc_zero`, `gcc_int_width`, `gcc_or`, `gcc_int_cast`, signed/unsigned int-to-float casts, float-to-int casts, `high`, `low`, and concat helpers.
- `type_kind_to_gcc_type` maps rustc integer type kinds to GCC `CType`.
- Non-native 128-bit integers are represented as two-element arrays of 64-bit halves, ordered by target endianness.

## Control Flow

Native integer and bool operations lower directly to libgccjit unary or binary operations, with casts inserted when operand types differ. Vector operands are generally passed through GCC vector binary operations or bitcast to compatible vector types. Non-native integer operations split into high and low halves or call helper routines.

Add/sub for non-native 128-bit integers call `__rust_i128_add`, `__rust_u128_add`, `__rust_i128_sub`, or `__rust_u128_sub`. Multiply/divide/remainder call compiler-rt-style helpers such as `__muloti3`, `__divti3`, `__udivti3`, and `__umodti3` depending on sign and operation. Shifts synthesize explicit control flow for shift amounts with the 64-bit bit set, zero shift, and ordinary cross-half shifts, updating the builder continuation block.

Non-native comparisons implement a compiler-rt-inspired compare returning 0, 1, or 2, then compare that result according to the requested `IntPredicate`. Pointer comparisons cast both operands to `usize` because GCC cannot compare pointers to different objects. Checked native operations use GCC `__builtin_*_overflow`; non-native overflow calls use Rust/compiler-builtins helpers and manage indirect return ABIs when necessary.

Integer constants and casts either use libgccjit native integer rvalues or construct/extract low/high array halves. Float conversions for non-native integers call compiler helper routines such as `__floattisf`, `__floatuntidf`, `__fixdfti`, and `__fixunstfti`.

## Dependencies

- `builder.rs` exposes `Builder`, `ToGccComp`, `overflow_call`, block switching, and function-local creation.
- `context.rs` supplies integer type caches, native/non-native classification, target endianness, and GCC context access.
- `common.rs` supplies signedness and type-reflection helpers.
- rustc ABI and callconv types are used to model helper-function ABI for overflow operations.
- `rustc_codegen_ssa` supplies predicates, type kinds, overflow op enums, and builder traits.

## Integration Points

- `builder.rs` delegates most integer, checked-binop, cast, and compare operations here.
- `common.rs` constant creation uses `gcc_int`, `gcc_uint`, and `gcc_uint_big`.
- `context.rs` chooses whether 128-bit integer types are native or array-backed; that choice controls almost every branch in this file.
- External helper function names must match compiler-builtins/libgcc availability during link.

## Risks

- Non-native integer correctness depends on target endianness handling in `high`, `low`, and concat helpers.
- Several comments flag incomplete signed/unsigned comparison handling for non-native integers.
- Helper functions are declared ad hoc at use sites; missing symbols or ABI mismatches will become link or runtime failures.
- `gcc_int_cast` sign-extends native-to-non-native values using a comparison against zero, but unsigned and signed intent is controlled by callers.
- Shift lowering manually creates blocks and must keep builder state synchronized.
- `type_kind_to_gcc_type` has `unimplemented!()` for non-integer kinds.
- Byte-swap and conversion helpers rely on GCC builtins and compiler helper names that may vary by target/toolchain.

## Test/Build Signals

- Integer tests should cover all widths, signedness, bool, pointers, vectors, native 128-bit targets, and non-native 128-bit targets.
- Non-native 128-bit tests need add/sub/mul/div/rem, shifts by 0, below 64, exactly/above 64, comparisons, casts, constants, and byte swaps.
- Checked arithmetic tests should cover native `__builtin_*_overflow` paths and non-native helper paths, including indirect return ABI cases.
- Big-endian targets are important for validating high/low ordering.
- Link tests should ensure all referenced `__rust_*`, `__*ti3`, `__float*`, and `__fix*` helpers are available.
