# Research: sources/rust/compiler/rustc_codegen_gcc/src/intrinsic/llvm.rs

## Purpose
`llvm.rs` bridges Rust/LLVM intrinsic names to GCC/libgccjit target builtins for `rustc_codegen_gcc`. It contains the x86-heavy mapping table plus compatibility shims for LLVM and GCC intrinsic ABI differences: missing mask passthrough operands, different argument order, pointer-out results, tuple-like returns, scalar-versus-vector forms, and unsupported tile intrinsics lowered to traps.

## Important APIs/Data Structures
- `intrinsic(name, cx)` returns a `gccjit::Function` for an LLVM intrinsic name, caching the chosen GCC builtin in `cx.functions`.
- `adjust_intrinsic_arguments(builder, gcc_func, args, func_name)` rewrites call operands when the GCC builtin signature does not match the LLVM intrinsic signature.
- `adjust_intrinsic_return_value(builder, return_value, func_name, args, args_adjusted, orig_args)` rebuilds LLVM-expected return shapes after calls to GCC builtins that return through pointer arguments or expose a different scalar/vector result.
- `adjust_function(context, func_name, func_ptr, args)` can redirect a selected builtin pointer for special AVX-512 FP16 cases.
- `ignore_arg_cast(func_name, index, args_len)` suppresses argument type checks for positions intentionally rewritten by the adjustment layer.
- Local type builders `encode_key_128_type`, `encode_key_256_type`, `aes_output_type`, and `wide_aes_output_type` construct packed struct layouts used to emulate LLVM return aggregates for key-locker AES intrinsics.

## Control Flow
LLVM intrinsic lowering enters through `intrinsic()`. In non-`master` builds, only a tiny fallback map is available for pause and xgetbv. In `master` builds, the function first handles special builtins that must use `get_builtin_function`, such as `llvm.prefetch`, `llvm.aarch64.isb`, and scalar `sqrt.f32`, then maps many explicit LLVM names to GCC target builtins. The explicit table covers AVX, AVX-512, AVX-512 FP16, xsave/xrstor, fma, vector popcount/count-leading-zeroes, gather/scatter, key locker AES, and unsupported AMX/tile operations. Unknown names fall through to generated architecture mapping via `map_arch_intrinsic`, with `old_archs.rs` and `archs.rs` included under `feature = "master"`.

At call construction time, `adjust_intrinsic_arguments()` compares the GCC function parameter count with the current operand count. If counts differ, it inserts passthrough vectors or undefined locals, appends all-ones masks, removes unused LLVM boolean flags, synthesizes result pointer locals, or combines split high/low arguments. If counts already match, it still fixes semantic mismatches such as scalar FMA operands that GCC expects as vectors, reversed operands for some reciprocal/sqrt/range/reduce builtins, `ldmxcsr` pointer dereference, and `dpps256` immediate narrowing.

After the call, `adjust_intrinsic_return_value()` restores LLVM-visible return values. It extracts the first lane from scalar operations lowered through vector builtins, builds `{carry, result}` aggregates for addcarry/subborrow when a result pointer was inserted, stores `stmxcsr` into the original pointer argument, assembles rdrand/rdtscp structs, converts `fma` back to f16, and copies key-locker/AES out-parameter arrays into synthetic struct returns.

## Dependencies
- libgccjit types and constructors: `Context`, `Function`, `FunctionPtrType`, `RValue`, `Type`, `Field`, vector constructors, struct constructors, casts, bitcasts, dereferences, and target builtin lookup.
- `Builder` methods for current function locals, block assignments, integer/vector types, and low-level value construction.
- `CodegenCx` function caches, GCC context, and `new_array_type`.
- Generated or legacy architecture mapping from included `old_archs.rs` and `archs.rs` in `master` builds.
- GCC target builtin names and signatures, especially x86 builtins whose ABI differs from LLVM intrinsic signatures.

## Integration Points
- `mod.rs` calls `llvm::intrinsic()` from `codegen_llvm_intrinsic_call()` when it needs a callable libgccjit function for an LLVM intrinsic.
- The generic call builder path is expected to call the adjustment helpers around target-builtin calls so that function pointer selection, argument casts, actual operands, and return value reconstruction agree.
- `cx.functions` stores resolved builtin functions by GCC name, sharing them with other codegen paths that manage declarations and attributes.
- The architecture fallback table keeps older generated translations reachable without requiring the main explicit x86 mapping to list every legacy intrinsic.

## Risks
- Most mappings are stringly typed and signature-sensitive. A GCC builtin rename, signature change, or target-feature difference can silently make an intrinsic call malformed.
- Many argument rewrites depend on exact parameter positions and vector widths; off-by-one errors can pass masks, immediates, or passthrough values to the wrong operand.
- Some shims use undefined locals as passthrough placeholders. If a builtin reads a supposedly inactive passthrough lane, behavior can become target-dependent.
- Unsupported AMX/tile intrinsics map to `__builtin_trap`, which is deliberate but can hide missing feature support until runtime/codegen tests exercise those paths.
- `adjust_function()` identifies one AVX-512 FP16 case by formatting an argument and checking whether it ends in `255`; this is fragile and explicitly marked as a workaround.
- Return aggregate layouts for key-locker/AES intrinsics must match rustc/LLVM expectations, including packing under `feature = "master"`.

## Test/Build Signals
- Build with `feature = "master"` is required to exercise the full mapping, `get_target_builtin_function`, and included architecture tables.
- Targeted x86 codegen tests should cover AVX-512 masks, FP16 scalar/vector FMA, count/popcount vectors, xsave/xrstor, rdrand/rdtscp, stmxcsr/ldmxcsr, prefetch, and key-locker AES intrinsics.
- Tests should include both argument-count mismatch cases and same-count reorder/cast cases, because both branches of `adjust_intrinsic_arguments()` contain important rewrites.
- Non-`master` builds should confirm unsupported LLVM intrinsics fail clearly while the small supported fallback set still compiles.
- Runtime or assembly inspection is useful for trap-mapped tile intrinsics and for pointer-out return reconstruction, where the generated call can compile but produce wrong aggregate layout.
