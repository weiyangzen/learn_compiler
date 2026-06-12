# Research: sources/rustc_codegen_gcc/src/intrinsic/llvm.rs

## Purpose

This file maps LLVM intrinsic names to GCC/libgccjit builtins for the GCC codegen backend and compensates for ABI, argument-order, and return-shape differences between LLVM intrinsic contracts and GCC target builtin contracts. It is primarily an x86 and AVX/AVX-512 adapter, with special handling for prefetch, AArch64 barriers, f16/f128 related calls, key locker/AES key-load intrinsics, carry/borrow intrinsics, RDRAND/RDTSCP, save/restore state intrinsics, and tile intrinsics that currently fall back to `__builtin_trap`.

Under `feature = "master"`, the file exposes the large target-builtin mapping through `intrinsic`, includes generated/legacy architecture mapping tables, and uses target builtins. Without that feature, only a minimal fallback intrinsic set is available.

## Important APIs and Data Structures

The public adapter APIs are:

- `adjust_function(context, func_name, func_ptr, args) -> RValue`: can replace the selected builtin function pointer for specific AVX-512 FP16 complex multiply-add cases when a mask argument implies a different GCC builtin.
- `adjust_intrinsic_arguments(builder, gcc_func, args, func_name) -> Cow<[RValue]>`: rewrites LLVM-style argument lists to match GCC builtin signatures.
- `adjust_intrinsic_return_value(builder, return_value, func_name, args, args_adjusted, orig_args) -> RValue`: converts GCC builtin results and pointer-out parameters back into LLVM intrinsic return shapes.
- `ignore_arg_cast(func_name, index, args_len) -> bool`: marks positions where normal type checking/casting should be skipped because this file deliberately patches arguments later.
- `intrinsic(name, cx) -> Function`: resolves an LLVM intrinsic name to a GCC/libgccjit function.

Internal struct-layout helpers create synthetic return types for GCC builtins that split LLVM return values across a direct return and pointer-out storage:

- `encode_key_128_type` and `encode_key_256_type` create packed-compatible `EncodeKey128Output` / `EncodeKey256Output` structs containing a status field and multiple `m128i` vectors.
- `aes_output_type` creates `AesOutput` with a status byte and one `m128i`.
- `wide_aes_output_type` creates `WideAesOutput` with a status byte and eight `m128i` values.

Important data shapes are `gccjit::RValue`, `Function`, `FunctionPtrType`, `Type`, `Field`, `CType`, and the backend-specific `Builder` / `CodegenCx`.

## Control Flow

LLVM intrinsic lowering first resolves an intrinsic name through `intrinsic`. In `feature = "master"`, the function matches many LLVM names directly to GCC target builtins, handles a few special cases with `get_builtin_function`, and otherwise delegates unknown names to `map_arch_intrinsic(name)` from included architecture mapping files. The non-master path only supports a tiny subset and otherwise panics via `unimplemented!`.

After the builtin is chosen, call setup relies on the adjustment helpers. `adjust_function` can rewrite the function pointer for two AVX-512 FP16 mask3 round builtins by inspecting the fourth argument textually. `adjust_intrinsic_arguments` first strips all arguments for `__builtin_trap` tile fallbacks. It then branches on whether the GCC parameter count differs from the current argument count. Most mismatches add missing passthrough vectors, all-ones masks, rounding immediates, pointer-out locals, or reorder arguments. Cases with matching counts still need semantic adjustments such as argument swaps, casts, pointer dereferences, and immediate narrowing.

`adjust_intrinsic_return_value` runs after the GCC builtin call. It extracts scalar lanes from vector results for scalar FMA cases, builds tuple-like structs for addcarry/subborrow, RDRAND, RDTSCP, encodekey, and AES key-load intrinsics, writes `stmxcsr` output through the original pointer argument, and casts the `fma` fallback result back to f16.

`ignore_arg_cast` is a guardrail for call construction: it suppresses casts for known positions where the apparent LLVM argument type does not match the GCC builtin type because this file inserts or reorders data.

## Dependencies

The file depends on `gccjit` for function/type/value construction, `rustc_codegen_ssa::traits::BuilderMethods` for builder operations, and local backend types from `crate::builder::Builder` and `crate::context::{CodegenCx, new_array_type}`. It includes `old_archs.rs` and `archs.rs` when built with `feature = "master"`, so the architecture mapping tables are part of this module at compile time.

The logic also assumes target builtin names and signatures exposed by GCC/libgccjit, especially many `__builtin_ia32_*` names. Several adjustments use libgccjit type inspection such as `get_param_count`, `get_param_type`, `dyncast_vector`, vector constructors, casts, bitcasts, stack locals, and field access.

## Integration Points

`mod.rs` calls `llvm::intrinsic` from `codegen_llvm_intrinsic_call` to resolve raw LLVM intrinsic declarations. The broader call path is expected to invoke this file's adjustment functions around the actual GCC call to make the selected builtin callable with Rust/LLVM-style operands.

The included `old_archs.rs` and `archs.rs` mappings are the fallback for intrinsic names not covered explicitly in the main match. `cx.functions` caches resolved builtins by GCC name, and `cx.context.get_target_builtin_function` is used for target-specific builtins under the master feature.

The AES/keylocker helpers integrate with `new_array_type` and builder-created stack locals to bridge GCC pointer-output builtins with LLVM aggregate return conventions. State intrinsics such as `xsave`, `xrstor`, `stmxcsr`, and `ldmxcsr` bridge Rust/LLVM pointer or split-integer conventions to GCC builtin signatures.

## Risks

This file is high risk because many cases are hand-maintained ABI shims. A wrong argument index, mask value, vector width, or parameter type can silently generate incorrect machine code. Several comments explicitly call the implementation a workaround or hack.

`adjust_function` relies on `format!("{:?}", args[3]).ends_with("255")`, which is brittle because it inspects debug text rather than a structured constant. Many argument patches create `undefined_for_intrinsic` locals or zero vectors as passthrough operands; if a GCC builtin observes those lanes unexpectedly, behavior may differ from LLVM.

The file has extensive feature-gated behavior. Non-master builds support only a minimal set. Master builds include generated architecture maps and target builtins; availability depends on GCC/libgccjit version and target support.

Tile intrinsics map to `__builtin_trap` and have arguments stripped, so they compile as traps rather than implementing the requested operation. Some mappings intentionally use comments such as `FIXME` for unsupported AArch64 barrier semantics, missing tile builtins, and non-ideal FMA/f16 paths.

Pointer-output rewrites for AES, encodekey, RDRAND, RDTSCP, and CSR state are sensitive to synthetic struct layout. The `feature = "master"` packed-struct calls suggest layout compatibility is important and may differ across libgccjit feature sets.

## Test and Build Signals

Useful build signals are successful compilation under both master and non-master feature configurations, because the available intrinsic set and included mapping tables differ. Warnings around unused variables are intentionally suppressed for non-master `adjust_function`.

Behavioral tests should exercise LLVM intrinsic calls that hit each adjustment category: missing mask/passthrough operands, reordered scalar/vector operands, pointer-output return reconstruction, `stmxcsr`/`ldmxcsr`, xsave/xrstor split-mask packing, f16 `fma`, and trap-backed tile intrinsics. The highest-value regression cases are addcarry/subborrow tuple returns, AES/keylocker aggregate returns, AVX-512 mask/rounding immediates, and intrinsics that share one GCC builtin but have different LLVM arities.

Because the file depends on target builtins, target-specific compile tests are more meaningful than host-only unit checks. Failures are likely to appear as libgccjit type errors, missing builtin names, invalid immediate diagnostics, or runtime mismatches in generated code.
