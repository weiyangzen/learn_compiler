# Research: sources/rust/library/stdarch/crates/stdarch-gen-loongarch/lasxintrin.h

## Purpose

This header provides the LoongArch LASX C intrinsic surface used by `stdarch-gen-loongarch`. It is copied from GCC's `gcc/config/loongarch/lasxintrin.h` lineage and exposes 256-bit Loongson Advanced SIMD Extension operations through `__lasx_*` names. The file is almost entirely a binding layer: it defines vector types, gates the API on `__loongarch_asx`, and maps each public intrinsic wrapper directly to a compiler builtin named `__builtin_lasx_*`.

For compiler research, the file is useful as a dense source of instruction metadata. Each wrapper is preceded by comments recording the assembly operand format and the vector/immediate types used by the instruction template. The Rust generator can mine those comments and signatures to understand LoongArch LASX instruction names, operand ordering, vector widths, immediate-width constraints, memory operands, and 128/256-bit conversion cases.

## Important APIs and Data Structures

- The public vector aliases are 256-bit GCC vector types: `v32i8`, `v32u8`, `v16i16`, `v16u16`, `v8i32`, `v8u32`, `v4i64`, `v4u64`, `v8f32`, and `v4f64`. Each primary alias is 32-byte aligned, with alternate low-alignment aliases such as `v32i8_b`, `v16i16_h`, `v8i32_w`, `v4i64_d`, `v8f32_w`, and `v4f64_d`.
- Public user-facing LASX vector types are `__m256`, `__m256i`, and `__m256d`, all declared as 32-byte vectors with `__may_alias__`.
- The header includes `<lsxintrin.h>`, so the LASX file can reuse LSX 128-bit types such as `__m128`, `__m128i`, `__m128d`, `v4f32`, `v2f64`, and `v2i64` in the optional conversion block.
- There are 758 LASX builtin wrapper sites in this file: 555 `extern __inline` function wrappers and 203 macro wrappers.
- Regular register-register operations are inline functions. They cast `__m256*` arguments to the exact signed, unsigned, float, or double vector type expected by the backend builtin, call `__builtin_lasx_*`, then cast the result back to `__m256`, `__m256i`, or `__m256d`.
- Immediate-taking operations are macros, for example `__lasx_xvslli_*`, `__lasx_xvmaxi_*`, `__lasx_xvpermi_*`, `__lasx_xvld`, `__lasx_xvst`, and `__lasx_xvrepli_*`. The comments encode immediates such as `ui2`, `ui3`, `ui4`, `ui5`, `ui6`, `ui8`, `si5`, `si8`, `si9`, `si10`, `si11`, `si12`, and `i13`.
- Major integer families include shifts and rounded shifts (`xvsll`, `xvsra`, `xvsrar`, `xvsrl`, `xvsrlr`), bit operations (`xvbitclr`, `xvbitset`, `xvbitrev`), arithmetic (`xvadd`, `xvsub`, `xvavg`, `xvavgr`, `xvmax`, `xvmin`, `xvmul`, `xvmuh`, `xvdiv`, `xvmod`), comparisons (`xvseq`, `xvslt`, `xvsle`), saturation and narrowing (`xvsat`, `xvssr*`, `xvsr*`), widening/even/odd operations (`xvaddwev`, `xvaddwod`, `xvsubwev`, `xvsubwod`, `xvmulwev`, `xvmulwod`, `xvmaddwev`, `xvmaddwod`), and byte/bit masks (`xvmsk*`, `xvset*`, `xvclr*`).
- Floating-point families include `xvfadd`, `xvfsub`, `xvfmul`, `xvfdiv`, fused multiply-add/subtract variants, `xvfsqrt`, reciprocal and reciprocal-square-root estimates, `xvfrint`, `xvflogb`, `xvfclass`, integer/float conversions (`xvftint*`, `xvffint*`), and 44 floating compare wrappers under `xvfcmp_*`.
- Memory and lane movement APIs include `xvld`, `xvst`, `xvldx`, `xvstx`, `xvstelm_*`, `xvldrepl_*`, `xvpickve*`, `xvreplve*`, `xvreplgr2vr*`, `xvinsgr2vr*`, `xvpermi_*`, `xvshuf*`, `xvbitsel*`, `xvilv*`, `xvpick*`, and `xvpack*`.
- The optional `__loongarch_asx_sx_conv` block defines cast, concatenate, extract, and insert APIs between LSX 128-bit vectors and LASX 256-bit vectors: `__lasx_cast_128*`, `__lasx_concat_128*`, `__lasx_extract_128_*`, and `__lasx_insert_128_*`.

## Control Flow

The file has no runtime control-flow graph in the normal application sense. Its control flow is preprocessor-driven and each intrinsic body is straight-line.

1. The file includes `<lsxintrin.h>`, opens the `_GCC_LOONGSON_ASXINTRIN_H` include guard, and enters the LASX API only when `__loongarch_asx` is defined.
2. It declares the LASX vector typedefs and public `__m256*` aliases.
3. It emits a long sequence of wrappers. For inline functions, the body contains a single `return` statement calling the corresponding `__builtin_lasx_*`. For macros, the expansion is a single casted builtin call, often preserving constant immediates for compiler validation.
4. Near the end, the file conditionally enters `#if defined (__loongarch_asx_sx_conv)` and exposes wrappers that bridge 128-bit LSX vectors with 256-bit LASX vectors.
5. The file closes the conversion block, the LASX target-feature block, and the include guard.

Within each wrapper family, control is regular and table-like: four lane-width variants usually appear together (`_b`, `_h`, `_w`, `_d`), with signed and unsigned variants split by the vector type casts (`v32i8` versus `v32u8`, etc.). Floating operations follow two-lane-width variants (`_s` for eight 32-bit floats and `_d` for four 64-bit doubles). The generator-facing comments immediately before each wrapper are part of this control structure because they describe how to interpret the subsequent declaration.

## Dependencies

- The header depends on GCC/Clang-style vector attributes: `vector_size`, `aligned`, and `__may_alias__`.
- All executable semantics depend on the compiler exposing LoongArch LASX backend builtins named `__builtin_lasx_*`. The header itself does not implement arithmetic, memory, shuffle, or conversion behavior.
- The whole public LASX surface depends on the compile-time target macro `__loongarch_asx`; without it, the include guard is defined but the LASX typedefs and wrappers are omitted.
- 128/256 conversion wrappers additionally depend on `__loongarch_asx_sx_conv`.
- `<lsxintrin.h>` is required for inherited LSX definitions, especially the 128-bit vector types used by conversion helpers.
- Memory wrappers depend on C pointer semantics through `void *` operands and byte offsets encoded as signed immediates or integer index registers.
- This file has no direct Rust code dependency, but it is located under `crates/stdarch-gen-loongarch`, so the comments, names, and C signatures are likely treated as source data by the LoongArch intrinsic generation path.

## Integration Points

- C and C-compatible frontend users include this header to call LASX intrinsics directly when compiling for LoongArch with ASX enabled.
- The Rust `stdarch-gen-loongarch` workflow can use the header as an instruction catalog. The comments provide assembly formats such as `xd, xj, xk`, `xd, xj, ui5`, `xd, rj, rk`, `xd, xj, vk`, and memory forms, while the function signatures provide Rust-relevant input/output vector types.
- The type aliases integrate compiler builtin types with the public `__m256*` API. The wrapper casts are the boundary between public aliases and backend builtin signatures.
- The file integrates LASX with LSX through the final conversion block. Those helpers let code cast, concatenate, extract, and insert 128-bit halves, which matters for APIs that need to move between existing LSX and newer LASX vector widths.
- Immediate macro wrappers are integration points with compiler constant checking. Because they are macros rather than inline functions, compile-time constants can flow directly to backend builtins that require immediate operands.
- Memory wrappers (`xvld`, `xvst`, `xvldx`, `xvstx`, `xvldrepl_*`, `xvstelm_*`) are integration points between vector registers and ordinary C memory, so they are also the main ABI and alignment boundary in this file.

## Risks

- The file is mechanically repetitive. A single wrong cast, suffix, builtin name, or comment can misdescribe one instruction while neighboring wrappers still look correct.
- Signedness is encoded only through casts to `v*i*` or `v*u*` aliases. Accidentally using a signed vector for an unsigned builtin family, or vice versa, would compile but produce incorrect comparison, saturation, widening, or max/min semantics.
- Immediate ranges are documented in comments and delegated to backend builtin validation. The macros do not locally enforce `uiN` or `siN` ranges, so generator logic must preserve those constraints elsewhere.
- Macro wrappers evaluate arguments according to macro expansion rules. Most wrappers use each operand once, but callers and generators should still treat them differently from ordinary functions.
- Memory intrinsics expose raw `void *` pointers and offsets. Alignment, validity, object lifetime, and offset range errors are not guarded by this header.
- The conversion block includes a comment warning that some assembly instruction formats are not described exactly according to generated assembly, because the Rust frontend distinguishes builtins by analyzing assembly format. This is a direct risk for any parser that treats those comments as fully canonical.
- The header is imported from GCC source with GPL/runtime-exception licensing text. Any generated derivative must respect the repository's intended source-import and licensing model.
- Since all semantics are delegated to compiler builtins, portability depends on compiler support for the exact LASX builtin set and target macros. A compiler with partial LASX support may fail at compile time rather than degrade gracefully.

## Test and Build Signals

- The source file itself contains no tests, assertions, or build scripts.
- Structural build signals are the include guard, the `__loongarch_asx` feature gate, the `__loongarch_asx_sx_conv` secondary feature gate, and successful parsing of all GCC vector typedefs and inline wrappers.
- A basic compilation signal would be a LoongArch ASX-targeted C translation unit that includes this header and references representative wrappers from integer, floating, memory, immediate, and conversion families.
- Immediate wrappers should be tested with both valid and invalid constants to confirm backend diagnostics for `uiN` and `siN` operands are preserved through macro expansion.
- Memory wrappers need compile tests for `void *` operands and runtime tests on LASX hardware or emulation to verify load/store, lane store, indexed load/store, and replicated-load behavior.
- Generator tests should check that the 758 builtin wrapper sites are discoverable, that inline functions and macro wrappers are handled separately, and that the final `__loongarch_asx_sx_conv` block is not accidentally merged into the unconditional LASX surface.
- No local build or test command was run for this report; signals are based only on the requested source file.
