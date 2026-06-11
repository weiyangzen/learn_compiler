# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX10.td

Source group: `group-006620-f60f99d7e7ae`
Grouped report: `Docs/researches/groups/group-006620-f60f99d7e7ae_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX10.td`
- Purpose: TableGen definitions for AVX10.2-era X86 instructions, especially new VNNI/VNNI-FP16, min/max, saturating conversions, BF16 arithmetic, FP8 conversions, compare/classify ops, COMI/UCOMI-style ops, MOVRS, SM4 EVEX forms, and assorted scalar/vector conversion instructions.
- Important symbols/configuration:
  - Reusable multiclasses organize instruction families: `avx10_minmax_*`, `avx10_sat_cvt_*`, `avx10_cvttp*`, `avx10_cvt_s_ds`, `avx10_cvt2ps2ph`, `avx10_convert_3op`, `avx10_convert_2op_nomb`, `avx10_fp_binop_bf16`, `avx10_vcmp_bf16`, `avx10_fma3p_*_bf16`, `avx10_com_ef`.
  - Feature gating is consistently `HasAVX10_2`, often combined with `HasMOVRS`, `HasSM4`, or `In64BitMode`.
  - Many families define full VL coverage (`EVEX_V128/256/512`), masking, zero-masking, broadcast loads, SAE/RC variants, and instruction aliases for size-specific spellings.
  - BF16 coverage is extensive: `VADDBF16`, `VSUBBF16`, `VMULBF16`, `VDIVBF16`, `VMINBF16`, `VMAXBF16`, `VCMPBF16`, `VSQRTBF16`, `VRSQRTBF16`, `VRCPBF16`, `VGETEXPBF16`, `VSCALEFBF16`, `VREDUCEBF16`, `VRNDSCALEBF16`, `VGETMANTBF16`, `VFPCLASSBF16`, BF16 FMA variants.
  - Conversion surface is broad: saturating float/bfloat16-to-int families, FP8/BF8/HF8 converters, and scalar sat-trunc ops like `VCVTTSS2SIS`, `VCVTTSD2USI64S`.
- Dependencies: many generic X86 TableGen helpers from other files (`AVX512_maskable`, `avx512_vcvt_fp`, `avx512_fp_packed`, `avx512_fma3p_*`, `SM4_Base`, vector VT info records, scheduler width tables, EVEX CD8 helpers, SelectionDAG nodes like `X86vminmax`, `fp_to_sint_sat`, `X86cvttss2IntSAE`, etc.).
- Integration role: declarative expansion point for AVX10 backend support. It connects new ISA opcodes to SelectionDAG nodes, masking semantics, scheduling, operand forms, broadcast behavior, and assembler aliases. It also patches gaps with explicit `Pat` rules when generic multiclasses are insufficient, especially for 128-bit or masking cases.
- Risks:
  - This file relies heavily on multiclass composition; small template mistakes can silently replicate across many opcodes.
  - Several comments note disabled generic patterns and compensating explicit `Pat` rules, which is a maintenance hotspot.
  - Mixed use of exception-raising vs SAE/non-exception forms requires careful `Uses = [MXCSR]` / `mayRaiseFPException` settings.
  - There are obvious typo/comment quality issues (`Quardword`, `saturationn`, “diffrence”), which do not affect semantics but suggest careful review is warranted.
- Study notes:
  - Read by family, not top-to-bottom.
  - For any opcode, identify: predicate set, vector-width coverage, masking form, RC/SAE form, and whether explicit `Pat` overrides exist.
  - The most backend-relevant parts are the custom 128-bit masking patterns and the scalar sat-conversion multiclasses, because they bridge IR nodes to concrete EVEX encodings.
