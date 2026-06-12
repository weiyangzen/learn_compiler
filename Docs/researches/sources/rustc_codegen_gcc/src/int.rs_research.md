# Research: sources/rustc_codegen_gcc/src/int.rs

## Purpose

`int.rs` centralizes integer lowering for the `rustc_codegen_gcc` backend. Its main reason to exist is that libgccjit and some GCC targets do not uniformly support every Rust integer width as a native scalar, especially 128-bit integers on 32-bit platforms. The module therefore routes native integers and vectors through libgccjit operations while representing non-native wide integers as two-element arrays and lowering operations with helper calls or manual low/high-half algorithms.

The file extends both `Builder<'a, 'gcc, 'tcx>` and `CodegenCx<'gcc, 'tcx>`. `Builder` methods cover instruction-like operations used by the SSA builder, such as add, sub, shifts, comparisons, overflow operations, and byte swaps. `CodegenCx` methods provide constants, casts, bitwise helpers, low/high accessors, and integer/float conversion helpers shared by builder and intrinsic lowering.

## Important APIs and Data Structures

- `Builder::gcc_add`, `gcc_sub`, `gcc_mul`, `gcc_sdiv`, `gcc_udiv`, `gcc_srem`, and `gcc_urem` are the core arithmetic entry points. They dispatch to `additive_operation` or `multiplicative_operation`, which choose between direct `new_binary_op` emission and external helper calls for non-native integer arrays.
- `Builder::gcc_lshr` and `Builder::gcc_shl` lower shifts. Native and vector values use libgccjit shift operators, with casts to satisfy libgccjit type restrictions. Non-native integers are split into low/high halves and assembled with explicit basic blocks.
- `Builder::gcc_icmp` lowers integer and pointer comparisons. Non-native integers use a hand-built comparison result convention of `0`, `1`, or `2`; pointer comparisons are bitcast to `usize` when GCC would otherwise reject comparing different pointer objects.
- `Builder::gcc_checked_binop` implements checked add/sub/mul. Native integer operations call `__builtin_add_overflow`, `__builtin_sub_overflow`, or `__builtin_mul_overflow`; non-native or selected wider multiply paths call `operation_with_overflow`.
- `Builder::operation_with_overflow` emits external overflow helper calls with a `fn(T, T, &mut i32) -> T` shape, adjusted for C ABI return mode. It handles indirect return ABI by adding an explicit result pointer when needed.
- `Builder::gcc_not`, `gcc_neg`, `gcc_and`, `gcc_xor`, and `CodegenCx::gcc_or` implement unary and bitwise operations across booleans, native integers, vectors, and split non-native integers.
- `Builder::gcc_bswap` emits byte swaps. Native values call `__builtin_bswap{width}`; non-native values recursively byte-swap each half and swap low/high positions.
- `CodegenCx::gcc_int`, `gcc_uint`, `gcc_uint_big`, and `gcc_zero` construct integer constants, including split low/high array constructors for non-native values.
- `CodegenCx::gcc_int_width` reports native type width by size and hard-codes non-native integer width as 128 bits.
- `CodegenCx::gcc_int_cast`, `gcc_int_to_float_cast`, `gcc_uint_to_float_cast`, `gcc_float_to_int_cast`, and `gcc_float_to_uint_cast` lower integer and integer/float casts. Non-native integer/float conversions call compiler-rt/libgcc-style helpers such as `__floattisf`, `__floatuntidf`, `__fixtfti`, and `__fixunstfti` depending on signedness and float width.
- `CodegenCx::high`, `low`, `concat_low_high_rvalues`, and `concat_low_high` encode the two-half representation. They account for target endianness when selecting or constructing the array element order.
- `type_kind_to_gcc_type` maps rustc integer `TyKind` values to gccjit `CType` values, including `Int128t` and `UInt128t`, for native overflow builtin calls.

The key data representation is the non-native integer as an array whose element type is a native integer half. `low` and `high` hide endian-specific array indexing, and all manual arithmetic, shift, comparison, and cast paths depend on that abstraction being correct.

## Control Flow

Most public operations follow a three-way control-flow pattern:

1. If both operands are native integer or boolean types, emit direct libgccjit unary or binary operations, adding casts when libgccjit requires exact operand compatibility.
2. If both operands are vectors, emit vector operations directly or bitcast the second operand to the first operand type.
3. Otherwise, require both operands to be non-native array-backed integers, then either call an external helper or operate separately on the low/high halves and concatenate the result.

`additive_operation` uses external helpers for non-native addition and subtraction: `__rust_i128_add`, `__rust_u128_add`, `__rust_i128_sub`, and `__rust_u128_sub`. `multiplicative_operation` constructs names like `__divti3`, `__udivti3`, `__modti3`, `__umodti3`, `__multi3`, and `__umulti3` depending on operation and signedness.

Non-native shifts build explicit GCC basic blocks. For right shifts, the generated flow distinguishes shifts with bit 6 set, zero shifts, and shifts within the lower half. It computes the correct cross-half movement and sign fill for signed right shifts. Left shifts use a parallel structure, emitting a high-half-only result for shifts of at least 64, preserving the original value for zero shifts, and otherwise moving bits from low into high. Both shift paths end by switching the builder state to the synthesized `after` block because the methods insert control-flow edges directly.

`gcc_icmp` has the most elaborate branch structure. For non-native integers, it compares high halves first, then low halves if high halves are equal, storing a three-valued ordering result in a local. It then maps the requested `IntPredicate` to a final boolean comparison against that ordering code. Native comparisons may cast operands for pointer compatibility, function pointer compatibility, unsigned predicates, or mismatched non-vector operand types.

`operation_with_overflow` first creates an `overflow` local and helper parameters, computes a Rust layout for the requested width, adjusts the foreign C ABI, and detects whether the helper return is indirect. It then emits either `void helper(result_ptr, lhs, rhs, overflow_ptr)` or `T helper(lhs, rhs, overflow_ptr)`. Finally it assigns the call result to a local immediately so libgccjit evaluates the call at the intended program point before the overflow flag is read.

## Dependencies

The module depends directly on libgccjit through `gccjit::{BinaryOp, CType, ComparisonOp, FunctionType, Location, RValue, ToRValue, Type, UnaryOp}`. Those APIs are used to create constants, casts, binary/unary operations, comparisons, locals, array accesses, external functions, and calls.

It depends on rustc codegen and type infrastructure:

- `rustc_codegen_ssa::common::{IntPredicate, TypeKind}` supplies comparison predicates and GCC type-kind checks.
- `rustc_codegen_ssa::traits::{BackendTypes, BaseTypeCodegenMethods, BuilderMethods, OverflowOp}` connects these helpers to the standard rustc backend builder surface.
- `rustc_middle::ty::{self, Ty}` and `rustc_type_ir::{Interner, TyKind}` are used for checked-operation type normalization and integer-kind mapping.
- `rustc_abi::{CanonAbi, Endian, ExternAbi}` and `rustc_target::callconv::{ArgAbi, ArgAttributes, FnAbi, PassMode}` support endianness-aware low/high indexing and C ABI adjustment for overflow helper calls.

It also depends on crate-local abstractions:

- `crate::builder::{Builder, ToGccComp}` for the builder implementation and predicate conversion to GCC comparisons.
- `crate::common::{SignType, TypeReflection}` for signedness, unsigned/signed type conversion, native/non-native checks, vector checks, and type reflection helpers.
- `crate::context::CodegenCx` for GCC context access, target session access, primitive type handles, and codegen-wide helper methods.

External runtime/helper symbols emitted by this file include GCC/compiler-rt style functions such as `__divti3`, `__udivti3`, `__modti3`, `__umodti3`, integer/float conversion helpers, GCC builtins such as `__builtin_bswap*` and `__builtin_*_overflow`, and Rust-specific 128-bit helpers such as `__rust_i128_addo`, `__rust_u128_subo`, and `__rust_i128_mulo`.

## Integration Points

`builder.rs` calls these methods from the `BuilderMethods` implementation: arithmetic operations delegate to `gcc_add`, `gcc_sub`, `gcc_mul`, `gcc_sdiv`, `gcc_udiv`, `gcc_srem`, and `gcc_urem`; shifts delegate to `gcc_shl` and `gcc_lshr`; bitwise operations use `gcc_and`, `gcc_xor`, `gcc_not`, `gcc_neg`, and `CodegenCx::gcc_or`; checked arithmetic delegates to `gcc_checked_binop`; integer comparisons delegate to `gcc_icmp`.

`intrinsic/mod.rs` also uses the helpers for rotate, saturating arithmetic, exact overflow handling, bit tests, and 128-bit intrinsic lowering. In particular, saturating signed add/sub can call `operation_with_overflow` for 128-bit cases and then reuse `gcc_lshr`, `gcc_not`, `gcc_add`, and `gcc_int_cast` to construct saturation bounds.

The split-integer representation is an implicit contract with the backend type layer. Any code that represents `i128` or `u128` as a non-native array must preserve the same element width and endian interpretation expected by `low`, `high`, and `concat_low_high*`.

The external helper calls are integration points with the backend runtime/sysroot and libgcc/compiler-builtins availability. Generated code must be linked in an environment that provides the named `__*ti3`, `__float*`, `__fix*`, and `__rust_*` helper symbols.

## Risks

- Non-native 128-bit handling is sensitive to target endianness. Any mismatch between array construction and `low`/`high` indexing would silently corrupt arithmetic, comparisons, shifts, casts, and byte swaps on big-endian or little-endian targets.
- Several branches work around libgccjit limitations by casting operands. These casts are necessary for current behavior but can hide signedness mistakes, especially for shifts and signed-versus-unsigned comparisons.
- `gcc_icmp` contains FIXME notes around signed comparison for unsigned integers and casting for unsigned 128-bit comparisons. This is a high-risk area because comparison predicates define observable Rust semantics and affect many optimizations and intrinsics.
- `ashr` in `builder.rs` delegates to `gcc_lshr`, relying on type signedness for arithmetic right shift behavior. The comment says this still needs confirmation, so signed right shifts of non-native or casted values deserve focused testing.
- Helper-call naming and ABI handling must match the runtime exactly. `operation_with_overflow` adjusts for C ABI return mode, but a wrong width, signedness, helper prototype, or indirect-return decision would produce ABI-incompatible calls.
- The file manually inserts control-flow blocks for shifts, comparisons, and overflow/saturating paths. Each path must call `switch_to_block(after)` when it terminates the current block early; missing or misplaced state updates could create malformed control flow for later codegen.
- `gcc_uint_big` and the 128-bit constant paths contain FIXME comments about libgccjit lacking direct 128-bit value creation. Large constants therefore depend on shift/or construction or split arrays, which should be checked on targets with native and non-native 128-bit support.
- Vector support often uses bitcasts rather than semantic vector conversions. This is acceptable for bitwise-compatible vector types but risky if callers expect lane-wise numeric conversion.

## Test and Build Signals

The repository README for `rustc_codegen_gcc` describes the normal validation path as `./y.sh prepare`, `./y.sh build --sysroot --release`, a hello-world cargo build through `./y.sh cargo build --manifest-path tests/hello-world/Cargo.toml`, and the broader suite through `./y.sh test --release`. The same README notes that the backend requires a patched libgccjit, normally downloaded by the default configuration, and exposes dump-related environment variables such as `CG_GCCJIT_DUMP_GIMPLE`, `CG_GCCJIT_DUMP_RTL`, and `CG_GCCJIT_DUMP_CODE` for diagnosing generated GCC IR and assembly.

`Cargo.toml` defines the crate as a `dylib` backend named `rustc_codegen_gcc`, with a custom `lang_tests` test target at `tests/lang_tests.rs`, `gccjit` as a dependency, and the `master` feature enabled by default. That means compilation checks for this file are tied to rustc-private backend builds rather than an ordinary standalone library test.

The most relevant behavioral tests for this file are Rust programs exercising `i128` and `u128` arithmetic, signed and unsigned division/remainder, checked add/sub/mul, shifts by `0`, values below `64`, exactly/above `64`, comparisons across signedness boundaries, casts between integers and floats, byte swaps, pointer/function-pointer comparisons, and vector bitwise/arithmetic paths. Big-endian coverage is especially important because the low/high array representation changes index order.

The local `doc/tests.md` notes that UI test rustc commands can be inspected by adding `--test-args "--verbose"` to `./x.py test`. For failures involving this file, useful signals would include the emitted helper symbol names, whether indirect ABI returns are selected for overflow helpers, and GCC dumps around the manually generated blocks named `then`, `else`, `actual_else`, `b0`, and `after`.
