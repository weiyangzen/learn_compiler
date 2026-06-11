# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td/chunk-93fac0b42fb9-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td/chunk-93fac0b42fb9-00002-of-00003_research.md` |
| 3 | 524288-733823 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td/chunk-93fac0b42fb9-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-93fac0b42fb9-00001-of-00003`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td` (chunk 1/3)

This chunk is the AVX-512 TableGen core for X86 instruction definition reuse. It builds large families of EVEX instructions from a small set of multiclasses, covering masked/unmasked/zero-masked forms, pseudo ops, pattern selection, and encoding/scheduling metadata used by LLVM instruction selection, asm printing/parsing, machine encoding, and post-RA lowering.

**Important symbols/configuration**
- `AVX512_maskable_*` family is the main abstraction layer. It generates plain, `{k}`, and `{k}{z}` forms and wires them to DAG patterns such as `vselect_mask`, tied `$dst` passthrough operands, commutation flags, and mask constraints.
- Specialized variants handle scalar ops, 3-source ops, casted passthroughs, compares-to-mask (`AVX512_maskable_cmp`, `*_custom_cmp`), conversions, and FMA-style tied operands.
- Feature predicates gate availability and legality: `HasAVX512`, `HasVLX`, `HasDQI`, `HasBWI`, `HasBF16`, `HasFP16`, `HasCDI`, `HasVBMI`, `NoVLX`, `NoDQI`, `HasEGPR`, `In64BitMode`, `OptForSize`, `OptForSpeed`.
- Encoding/scheduling knobs are pervasive: `EVEX`, `EVEX_V128/V256/V512`, `EVEX_K/KZ/B`, `REX_W`, `WIG`, `VEX_LIG`, `EVEX_CD8<...>`, and many `SchedWrite*` classes.
- Vector type descriptors like `X86VectorVTInfo` / `AVX512VLVectorVTInfo` drive register classes, memory operands, broadcast strings, subregister indices, zero constants, and load/store fragments.

**Visible instruction groups**
- Pseudos/constants: `AVX512_*_SET0`, `*_SETALLONES`, `*_SEXT_MASK_*`, scalar zero pseudos such as `AVX512_FsFLD0SS/SD/SH`.
- Insert/extract families: `VINSERTF/I*`, `VEXTRACTF/I*`, plus many alternative-type and mask+bitcast lowering patterns.
- Broadcast families:
  - scalar broadcasts `VBROADCASTSS/SD`, `VPBROADCAST*`
  - subvector broadcasts `VBROADCASTI/F{32X4,64X4,64X2,32X8,...}`
  - mask-to-vector broadcasts `VPBROADCASTMW2D`, `VPBROADCASTMB2Q`
- Permute/blend: `VPERMI2*`, `VPERMT2*`, `VBLENDM*`, `VPBLENDM*`.
- Compare/fpclass:
  - scalar FP compares `VCMPSSZ`, `VCMPSDZ`, `VCMPSHZ`
  - packed integer compares `VPCMPEQ*`, `VPCMPGT*`, generic `VPCMP*` / `VPCMPU*`
  - packed FP compare families `VCMPPS/PD/PH`
  - `VFPCLASS*` scalar/vector families.
- Mask register support:
  - moves `KMOVB/W/D/Q`, GPR<->kreg, load/store, bitconvert helpers
  - unary/binary/test/shift ops: `KNOT`, `KAND`, `KOR`, `KXNOR`, `KXOR`, `KANDN`, `KADD`, `KORTEST`, `KTEST`, `KSHIFTL/R`
  - unpack/set-constant helpers: `KUNPCK*`, `KSET0/1*`.
- Loads/stores/moves:
  - aligned/unaligned vector loads/stores `VMOVAPS/APD/UPS/UPD/DQA*/DQU*`
  - no-VLX spill pseudos
  - scalar moves `VMOVSS/SD/SH` with mask-aware lowering
  - GPR/scalar/vector move bridges such as `VMOVDI2PDI*`, `VMOVPQIto64*`, `VMOV64toSD*`.
- Non-temporal moves: `VMOVNTDQA`, `VMOVNTDQ`, `VMOVNTPD`, `VMOVNTPS`.
- Integer arithmetic begins here with generic builders and instantiated ops like `VPADD`, `VPSUB`, saturating add/sub, `VPMULLD/W`; the chunk ends during `VPMULLQ`.

**Dependencies and integration role**
- Depends heavily on other X86 TableGen infrastructure not shown here: base instruction classes (`AVX512`, `AVX512PI`, `AVX512AIi8`, etc.), DAG nodes (`X86VPermt2`, `X86cmpm`, `masked_load`, `masked_store`, `X86VBroadcast*`), register classes (`VR128X/256X/512`, `VK*`, `GR*`, `FR*`), and scheduler models.
- This file is integration glue between LLVM IR/SelectionDAG idioms and concrete EVEX opcodes. Many patterns are legalization/canonicalization bridges:
  - widening narrow ops to 512-bit when `NoVLX`
  - commuting load operands to fit instruction forms
  - matching bitcasts around broadcasts/inserts/extracts/permutes
  - tying passthrough operands for mask semantics
  - routing pseudos to later expansion passes like `ExpandPostRAPseudos`.

**Risks / maintenance traps**
- Pattern density is very high; small changes can create ambiguity, missed folds, or unintended instruction preference shifts.
- Mask semantics are subtle: `{k}` passthrough vs `{k}{z}` zeroing is encoded through tied operands, `vselect_mask`, and special-cased scalar select nodes. Regressions here would silently change inactive-lane behavior.
- `NoVLX` lowerings rely on widening/extracting via subregisters; correctness depends on exact subreg indices, zeroing behavior, and mask width conversions.
- Several families intentionally disable unmasked patterns (`null_frag`) to reserve DQ/VBMI/BWI forms for masked cases only; removing that guard would change codegen selection.
- Many compare/broadcast/permute paths use `bitconvert`-based alternative typing. Those patterns are powerful but hard to reason about and easy to break if type/legalization rules change.
- Alias/pseudo instructions (`*.s`, SET0/SET1, no-VLX spill pseudos) mean final machine instructions may not resemble the matched node directly.

**Study notes**
- Best reading order in this chunk: start with `AVX512_maskable_custom` and `AVX512_maskable_common`, then `*_split`, `*_3src`, and compare variants. Most later families are thin wrappers over those templates.
- Track three axes while reading instantiated defs: feature predicate, vector width suffix (`Z`, `Z256`, `Z128`), and memory form (`rr`, `rm`, `rmb`, `mr`, `k`, `kz`).
- When debugging codegen, search for:
  - the instruction family `defm`
  - nearby lowering multiclasses for `NoVLX`, bitcasts, or broadcast forms
  - pseudo/alias definitions that may rewrite or rename the chosen op.
- This is only chunk 1/3; arithmetic/logical families after `VPMULLQ` are incomplete in the visible prompt.

### Chunk 2: `chunk-93fac0b42fb9-00002-of-00003`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td`

This chunk defines a large AVX-512 TableGen surface for X86 instruction encoding, assembly forms, scheduling, masking, and SelectionDAG pattern matching. It is a partial view focused on integer vector ops, logical ops, shifts/permutations, floating-point arithmetic, FMA, conversions, compares, reciprocal/sqrt helpers, and the start of integer truncation support.

Purpose:
- Generate EVEX AVX-512 instruction records for register, memory, broadcast-memory, masked, zero-masked, scalar, packed, rounding-control, and SAE forms.
- Connect LLVM IR/DAG nodes such as `mul`, `smax`, `and`, `any_fadd`, `X86fmin`, `X86vshlv`, `X86cvtp2Int`, `any_sint_to_fp`, and FMA-specific nodes to concrete X86 opcodes.
- Provide feature-gated variants for full ZMM AVX-512 and VL XMM/YMM forms through predicates like `HasAVX512`, `HasVLX`, `HasBWI`, `HasDQI`, `HasVBMI`, `HasIFMA`, and `HasFP16`.

Important symbols and configuration:
- Integer/misc multiclasses: `avx512_binop_all`, `avx512_packs_rm`, `avx512_packs_rmb`, `avx512_vpmadd`, `avx512_vptest`, `avx512_shift_*`, `avx512_var_shift_*`, `avx512_vperm_*`, `avx512_permil*`.
- FP multiclasses: `avx512_fp_scalar`, `avx512_fp_scalar_round`, `avx512_fp_scalar_sae`, `avx512_fp_packed`, `avx512_fp_round_packed`, `avx512_fp_sae_packed`, `avx512_fp_scalef_*`, `avx512_sqrt_*`, `avx512_fp14_*`, `avx512_fp28_*`.
- FMA multiclasses: `avx512_fma3p_213_*`, `avx512_fma3p_231_*`, `avx512_fma3p_132_*`, `avx512_fma3s_*`, plus extensive scalar FMA matching in `avx512_scalar_fma_patterns`.
- Conversion multiclasses: `avx512_vcvtsi*`, `avx512_cvt_s_int_round`, `avx512_cvt_s_all`, `avx512_cvt_fp_scalar*`, `avx512_vcvt_fp*`, `avx512_cvt_extend`, `avx512_cvt_trunc`, and specialized half/double/int conversion families.
- Naming convention is systematic: `Z` for 512-bit, `Z256` and `Z128` for VL forms, suffixes like `rr`, `rm`, `rmb`, `ri`, `mi`, `rrb`, `rk`, `rkz`, `mk`, `mkz` denote operand and mask/rounding forms.

Dependencies:
- Relies heavily on previously defined TableGen classes and records: `AVX512_maskable`, `AVX512_maskable_split`, `AVX512_maskable_scalar`, `AVX512_maskable_fma`, `AVX512_maskable_cvt`, `AVX512_maskable_cmp`, `AVX512`, `SI`, `I`, `Pat`, `InstAlias`.
- Uses vector type metadata records such as `v16f32_info`, `v8f64_info`, `avx512vl_i32_info`, `v8f16x_info`, including fields like `.VT`, `.RC`, `.FRC`, `.MemOp`, `.ScalarMemOp`, `.LdFrag`, `.BroadcastLdFrag`, `.KRCWM`, `.EltSize`, `.ExeDomain`, `.Suffix`.
- Uses scheduler descriptors such as `SchedWriteVecALU`, `SchedWriteVecIMul`, `SchedWriteFAddSizes`, `SchedWriteFMA`, `SchedWriteCvt*`, `SchedWriteFRcp`, `SchedWriteFRsqrt`, and folded/read-after-fold variants.
- Uses encoding modifiers including `EVEX`, `EVEX_V512`, `EVEX_V256`, `EVEX_V128`, `EVEX_B`, `EVEX_RC`, `EVEX_CD8`, `REX_W`, `T8`, `TB`, `PD`, `XS`, `XD`, `T_MAP5`, `T_MAP6`, `WIG`.

Integration role:
- This is a core X86 backend description file. TableGen consumes these definitions to produce instruction enums, encoders/decoders, assembler/disassembler behavior, scheduling metadata, and instruction-selection patterns.
- The `Pat` rules lower SelectionDAG forms into specific AVX-512 instructions, including special cases for mixed-type logical selects, scalar conversion idioms emitted by clang, `lrint`/`llrint`, NoVLX fallback sequences, and masked conversion/truncation forms.
- `InstAlias` entries preserve assembler compatibility for ambiguous forms, especially conversion instructions where suffixes like `{x}`, `{y}`, `{z}`, `{l}`, and `{q}` distinguish register widths or memory forms.

Risks:
- Predicate gating is subtle. Incorrect `HasVLX`, `HasBWI`, `HasDQI`, `HasFP16`, or `NoVLX` placement can expose illegal instructions or prevent legal fallback selection.
- Masked scalar forms are easy to get wrong because passthrough, zeroing, `COPY_TO_REGCLASS`, and low-lane preservation must match AVX-512 semantics.
- Rounding/SAE forms require correct `Uses = [MXCSR]`, `mayRaiseFPException`, `EVEX_B`, and `EVEX_RC`; mistakes affect both codegen correctness and exception behavior.
- Many conversion instructions have ambiguous memory/register widths, so aliases and explicit broadcast strings are correctness-critical for the assembler parser.
- Several comments note duplicate-pattern avoidance by operand ordering; refactoring these patterns could reintroduce TableGen duplicate pattern conflicts.
- EVEX compressed displacement parameters such as `EVEX_CD8<..., CD8VF/CD8VH/CD8VT1>` must match memory element scaling; wrong values break encoding.

Study notes:
- Read these definitions by family, not linearly: first understand one `multiclass`, then inspect each `defm` that instantiates it.
- Track three axes for each instruction: vector width, element type, and feature predicate.
- `rr`, `rm`, and `rmb` usually mean register-register, register-memory, and register-broadcast-memory; masked variants are generated by the AVX512 maskable helper classes.
- The file intentionally mixes declarative instruction definitions with hand-written `Pat` rules for DAG cases TableGen cannot infer cleanly, especially masking, bitcasts, scalar lane operations, and NoVLX lowering.

### Chunk 3: `chunk-93fac0b42fb9-00003-of-00003`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAVX512.td`

This chunk is a large TableGen slice defining AVX-512 X86 instruction records, encodings, scheduling classes, and SelectionDAG patterns. It is not ordinary runtime code; it feeds LLVM TableGen to generate assembler/disassembler, instruction selection, encoding, and scheduling metadata for the X86 backend.

Important symbols and instruction families include:

- Truncation and extension moves: `avx512_trunc_*`, `VPMOV*`, `VPMOVZX*`, `VPMOVSX*`, with special `NoVLX`/`NoBWI` fallback patterns.
- Gather/scatter and prefetch: `VGATHER`, `VPGATHER`, `VSCATTER`, `VPSCATTER`, `VGATHERPF*`, `VSCATTERPF*`.
- Mask/vector conversion: `VPMOVM2*`, `VPMOV*2M`, plus lowering through 512-bit forms when VLX is unavailable.
- Compress/expand: `VPCOMPRESS*`, `VCOMPRESS*`, `VPEXPAND*`, `VEXPAND*`, including memory compressing stores and expanding loads.
- FP immediate/SAE operations: `VREDUCE`, `VRNDSCALE`, `VGETMANT`, `VRANGE*`, `VFIXUPIMM*`.
- Shuffle/alignment: `VSHUFF*`, `VALIGN*`, `VPALIGNR`, `VUNPCK*`, `VSHUFPS`, `VSHUFPD`.
- Integer unary/vector ops: `VPABS`, `VPCONFLICT`, `VPLZCNT`, `VPOPCNT`, `VPSADBW`, byte shifts.
- Ternary logic: `VPTERNLOGD/Q`, with several `SDNodeXForm` immediate remappers for operand-order canonicalization.
- Crypto and polynomial ops: `VAES*`, `VPCLMULQDQ*`.
- Feature extensions: VBMI2 funnel shifts/rotates/compress/expand, VNNI dot-product ops, BITALG, GFNI, BF16, AVX512-FP16 conversions and complex FP16 FMA/multiply ops.

Key configuration is predicate-driven. Instruction availability is gated with `HasAVX512`, `HasVLX`, `HasBWI`, `HasDQI`, `HasCDI`, `HasVPOPCNTDQ`, `HasVAES`, `HasVPCLMULQDQ`, `HasVBMI2`, `HasVNNI`, `HasBITALG`, `HasGFNI`, `HasBF16`, `HasFP16`, plus negative predicates like `NoVLX` and `NoBWI`. Encoding and ABI-relevant modifiers include `EVEX`, `EVEX_V128/256/512`, `EVEX_CD8`, `EVEX_B`, `EVEX_K`, `EVEX_RC`, `REX_W`, `WIG`, `VVVV`, `T_MAP5`, `T_MAP6`, `PD`, `XS`, `XD`, `TA`, and `TB`.

Dependencies are mostly TableGen abstractions defined elsewhere in the X86 backend: `AVX512_maskable*`, `AVX5128I`, `AVX512Ii8`, `X86VectorVTInfo`, `AVX512VLVectorVTInfo`, register classes such as `VR128X`, `VR256X`, `VR512`, mask classes such as `VK*`, memory operands such as `i128mem`/`f128mem`, and SelectionDAG nodes/fragments such as `X86vtrunc`, `X86vmtrunc`, `X86VAlign`, `X86vpternlog`, `X86cvt*`, `loadv*`, `Pat`, and `PatFrag`.

Integration role: this file maps LLVM IR/DAG forms to concrete AVX-512 opcodes, operand layouts, mask forms, memory/broadcast forms, compressed displacement scaling, and scheduling models. The many multiclasses enforce consistency across element widths and vector lengths, while explicit `Pat` rules cover legalization gaps, intrinsic sequences, and optimized instruction selection.

Risks and maintenance hotspots:

- Predicate combinations are fragile; incorrect `HasVLX`, `NoVLX`, `HasBWI`, or `NoBWI` gating can select illegal instructions.
- Immediate transforms for `VPTERNLOG` and `VALIGN` are bit-sensitive; small mistakes silently change semantics.
- Mask passthrough versus zeroing forms rely on precise `rrk`/`rrkz`/`rmk`/`rmkz` naming and operand order.
- Several comments mark scheduling uncertainty with `FIXME`; generated scheduling may be approximate.
- FP16/BF16 sections use many aliases and special patterns because destination sizes and assembler spelling differ by width; assembler/disassembler regressions are plausible if edited carelessly.

Study notes: read this as declarative compiler backend code. Track each multiclass by the dimensions it abstracts: opcode, mnemonic, vector width, element width, feature predicate, memory form, mask form, and DAG node. For behavior changes, tests should cover instruction selection, assembly syntax, disassembly, feature gating, masked/zero-masked variants, broadcast forms, and no-VLX fallbacks.
