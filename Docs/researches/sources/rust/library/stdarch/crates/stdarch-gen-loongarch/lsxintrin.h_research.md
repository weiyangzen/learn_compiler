# Research: sources/rust/library/stdarch/crates/stdarch-gen-loongarch/lsxintrin.h

## Purpose

`lsxintrin.h` is the vendored GCC LoongArch SX intrinsic header used as an input surface for Rust `stdarch` LoongArch intrinsic generation. It exposes the C/C++ names, argument shapes, return types, immediate-operand annotations, and builtin mappings for 128-bit LSX vector operations. The file is guarded by `_GCC_LOONGSON_SXINTRIN_H` and only defines the LSX API when `__loongarch_sx` is set, so non-LSX builds can include it without receiving these declarations.

The header is mostly mechanical: each public `__lsx_*` intrinsic either wraps a `__builtin_lsx_*` compiler builtin in a GNU always-inline function or defines a macro for forms that need immediate constants. Comments before each intrinsic record the assembly operand form and GCC internal vector template types, which are important metadata for generators that infer lane widths, signedness, result types, and immediate ranges.

## Important APIs/Data Structures

The foundational data structures are 128-bit GCC vector typedefs. Signed and unsigned integer vectors cover byte, halfword, word, and doubleword lanes: `v16i8`, `v16u8`, `v8i16`, `v8u16`, `v4i32`, `v4u32`, `v2i64`, and `v2u64`. Floating vectors use `v4f32` and `v2f64`. Several alternate typedefs use lower alignments for memory-oriented lane views, such as `v16i8_b`, `v8i16_h`, `v4i32_w`, and `v2i64_d`.

The public ABI-facing aliases are `__m128i`, `__m128`, and `__m128d`, all declared as 16-byte vectors with `__may_alias__`. Integer intrinsics generally accept and return `__m128i`, single-precision floating intrinsics use `__m128`, and double-precision floating intrinsics use `__m128d`. Wrappers cast those public aliases to the builtin's expected lane vector type before calling `__builtin_lsx_*`, then cast the result back to the public alias.

The exported API surface is large: this file contains 23 typedefs, 519 `extern __inline` wrapper functions, 201 `#define __lsx_*` macros, and 720 builtin references. Major intrinsic families include shifts and rotates (`vsll`, `vsra`, `vsrl`, `vrotr` plus immediate variants), bit operations (`vbitclr`, `vbitset`, `vbitrev`, logical `vand`, `vor`, `vxor`, `vbitsel`), arithmetic (`vadd`, `vsub`, `vmax`, `vmin`, saturating and averaging variants), multiply/divide/modulo and widening operations, lane rearrangement (`vpick*`, `vilv*`, `vpack*`, `vshuf*`), scalar-vector transfers (`vreplgr2vr`, `vpickve2gr`, `vinsgr2vr`), memory operations (`vld`, `vst`, `vldx`, `vstx`, `vldrepl*`, `vstelm*`), branch/test helpers (`bz_*`, `bnz_*`), floating arithmetic/conversions/comparisons, and narrowing/rounding/saturating pack operations.

Immediate-taking APIs are usually macros rather than inline functions. The macro comments encode immediate kinds such as `ui1`, `ui2`, `ui3`, `ui4`, `ui5`, `ui6`, `ui7`, `ui8`, `si5`, `si8`, `si10`, `si12`, `si13`, and `idx`. This distinction matters because GCC builtins often require compile-time constants, and converting those macros into normal wrappers can break compilation or lose range checking.

## Control Flow

There is no runtime control flow beyond direct builtin dispatch. The file structure is:

1. Header provenance and license comment pointing at the GCC source snapshot.
2. Include guard `_GCC_LOONGSON_SXINTRIN_H`.
3. Feature gate `#if defined(__loongarch_sx)`.
4. Vector typedef block for LSX lane types and public aliases.
5. A long sequence of intrinsic wrappers and macros, grouped mostly by instruction families and lane widths.
6. A nested `#if defined(__loongarch_frecipe)` block around the approximate reciprocal and reciprocal-square-root estimate wrappers `__lsx_vfrecipe_s`, `__lsx_vfrecipe_d`, `__lsx_vfrsqrte_s`, and `__lsx_vfrsqrte_d`.
7. Closing `#endif` lines for `__loongarch_sx` and the include guard.

Each inline wrapper follows the same control pattern: receive public alias arguments, cast them to the exact GCC vector type named in the preceding "Data types in instruction templates" comment, call the corresponding builtin, and return the result cast to `__m128i`, `__m128`, `__m128d`, `int`, or `void`. Macro wrappers follow the same conversion pattern but preserve immediate arguments as macro parameters.

## Dependencies

This header depends on GCC/Clang-style vector extensions: `__attribute__((vector_size(...)))`, `aligned`, `__may_alias__`, `__gnu_inline__`, `__always_inline__`, and `__artificial__`. It also depends on compiler support for LoongArch LSX builtin names such as `__builtin_lsx_vadd_b`, `__builtin_lsx_vld`, and `__builtin_lsx_vfcmp_seq_s`. The API is only meaningful when compiling for LoongArch with LSX enabled, represented by `__loongarch_sx`; the recipe-estimate subset additionally depends on `__loongarch_frecipe`.

The header does not include other local headers and has no direct C preprocessor include dependency beyond compiler-provided builtin definitions. Its location under `stdarch-gen-loongarch` indicates it belongs to the LoongArch stdarch generation inputs, but this file itself only provides C preprocessor declarations and wrappers.

## Integration Points

The primary integration point is the Rust `stdarch` LoongArch generator. `lsxintrin.h` supplies the canonical C intrinsic signatures and builtin casts that the generator can translate into Rust intrinsic declarations and wrappers under `core_arch/src/loongarch64/lsx`. Its comments are also integration data: assembly formats such as `vd, vj, vk`, `vd, vj, ui5`, `vd, rj, si12`, and `cd, vj` indicate whether an operation is vector-vector, vector-immediate, memory, or condition/test-like.

The memory intrinsics connect vector operations to pointer-based loads/stores. `__lsx_vld` and `__lsx_vst` are immediate-offset macros using `void *` plus signed offsets; `__lsx_vldx` and `__lsx_vstx` are inline indexed forms using `long int`; `__lsx_vstelm_*` and `__lsx_vldrepl_*` expose element stores and replicated loads. These are especially relevant for Rust bindings because pointer types, mutability, alignment, and immediate constraints need careful translation.

The branch/test macros `__lsx_bz_*` and `__lsx_bnz_*` return `int` condition results from vector inputs, unlike most integer vector intrinsics that return `__m128i`. Floating compare wrappers return integer masks as `__m128i`; floating arithmetic and conversion wrappers move between `__m128`, `__m128d`, and `__m128i`. These type transitions are key integration points for generating correctly typed Rust APIs.

## Risks

The largest risk is mechanical drift from GCC. The file records a specific GCC blob URL and contains hundreds of wrappers, so small upstream changes to names, feature gates, builtin casts, or immediate ranges can silently desynchronize Rust-generated APIs if the vendored header is updated without regenerating and testing all downstream artifacts.

Immediate macros are fragile. Many builtins require compile-time constants and have narrow signed or unsigned ranges. A generator that treats macro intrinsics like ordinary inline functions, drops comments such as `ui3` or `si12`, or widens immediates without validation may produce Rust APIs that compile only for constants accidentally, emit worse diagnostics, or accept invalid values until backend compilation fails.

Type casts encode signedness and lane interpretation. For example, bit operations often cast to unsigned lane vectors, arithmetic comparisons use signed or unsigned variants, and floating comparisons return integer masks. Incorrectly mapping `V16QI` versus `UV16QI`, or using `__m128i` where `__m128`/`__m128d` is required, can preserve bit width while changing semantic interpretation.

Feature gating is another risk. Most declarations require `__loongarch_sx`, while only four recipe-estimate wrappers require `__loongarch_frecipe`. Downstream Rust cfg or target-feature handling needs to preserve that split so APIs are not exposed on targets whose compiler/backend cannot lower them.

Pointer and alignment behavior needs care. The typedefs include both naturally aligned and reduced-alignment vector views, but the public memory APIs accept `void *` and cast to vector builtin types. Rust bindings must make aliasing, alignment, offset, and safety expectations explicit enough for users and tests.

## Test/Build Signals

This file contains no standalone tests or executable build script. The direct build signal is successful preprocessing and compilation on a compiler that defines `__loongarch_sx` and supports the referenced `__builtin_lsx_*` names. With `__loongarch_frecipe` defined, the four recipe-estimate wrappers should also parse and lower; without it, those declarations should be omitted.

A useful local signal for this file is structural parsing: the header should retain the include guard, the outer `__loongarch_sx` gate, the nested `__loongarch_frecipe` gate, the typedef block, and the one-to-one naming pattern from `__lsx_*` to `__builtin_lsx_*`. Counts from the inspected version are 519 inline wrappers and 201 macro wrappers; large unexpected count changes after edits or source refreshes should prompt a generator diff review.

Because this is architecture-specific, ordinary host builds on non-LoongArch machines are insufficient. Meaningful validation requires a LoongArch-capable compiler accepting the relevant `__builtin_lsx_*` names and either native LoongArch execution or QEMU for generated test binaries.
