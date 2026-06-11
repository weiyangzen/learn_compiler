# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrSSE.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/X86/X86InstrSSE.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86InstrSSE.td/chunk-d29e90dddd95-00001-of-00002_research.md` |
| 2 | 262144-424566 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86InstrSSE.td/chunk-d29e90dddd95-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d29e90dddd95-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSSE.td`

Partial TableGen source defining X86 SSE-family instruction records and selection patterns from the start of `X86InstrSSE.td` through early SSE4.1 extract setup. It is a backend specification file used to generate LLVM instruction descriptions for encoding/decoding, instruction selection, scheduling, aliases, and side-effect modeling.

**Purpose and Scope**

This chunk covers SSE1/SSE2 scalar and packed FP operations, vector zero/all-ones pseudos, scalar and packed moves, conversions, compares, shuffles, unpacks, logical/arithmetic ops, non-temporal stores, prefetch/fence/MXCSR operations, SSE2 integer vector ops, SSE3/SSSE3 ops, and the beginning of SSE4.1 packed sign/zero extend and extract definitions.

**Important Symbols and Configuration**

Key multiclasses abstract repeated instruction forms:

- `sse12_fp_scalar`, `sse12_fp_scalar_int`, `sse12_fp_packed`, `sse12_fp_packed_logical_rm`: scalar/packed FP binary and logical instruction families.
- `sse12_move`, `sse12_move_rm`, `sse12_mov_packed`, `sse12_mov_hilo_packed`: scalar and packed move/load/store forms.
- `sse12_cvt_s`, `sse12_cvt_p`, `sse12_vcvt_avx`, `sse12_cvt_sint*`: scalar/packed FP/integer conversions.
- `sse12_cmp_scalar`, `sse12_ord_cmp`, `sse12_cmp_packed`: compare instructions, including EFLAGS-producing `COMI/UCOMI`.
- `sse12_shuffle`, `sse12_unpack_interleave`, `sse12_extr_sign_mask`: shuffle, unpack, and sign-mask extraction.
- `PDI_binop_*`, `sse2_pack`, `sse2_unpack`, `sse2_pshuffle`: SSE2 integer vector arithmetic, logical, shifts, pack/unpack, shuffle.
- `sse_fp_unop_*`, `sse1_fp_unop_p`, `sse2_fp_unop_p`: unary FP ops such as `sqrt`, `rsqrt`, `rcp`.
- `sse3_replicate_*`, `sse3_addsub`, `S3*_Int`: SSE3 replicate, addsub, horizontal add/sub.
- `SS3I_*`, `ssse3_palignr`: SSSE3 abs, horizontal integer ops, sign ops, byte shuffle, align.
- `SS41I_pmovx_*`: SSE4.1/AVX packed sign/zero extension setup.

Important instruction families visible include `MOVSS/MOVSD`, `MOVAPS/MOVUPS/MOVAPD/MOVUPD`, `CVT*`, `CMP*`, `UCOMI/COMI`, `SHUF*`, `UNPCK*`, `MOVMSK*`, `PAND/POR/PXOR/PANDN`, `ADD/SUB/MUL/DIV/MIN/MAX`, `SQRT/RSQRT/RCP`, `MOVNT*`, `PREFETCH*`, `CLFLUSH`, `PAUSE`, `SFENCE/LFENCE/MFENCE`, `LDMXCSR/STMXCSR`, `MOVDQA/MOVDQU`, `PADD*/PSUB*/PMUL*/PMIN*/PMAX*/PAVG*`, `PSLL*/PSRL*/PSRA*`, `PCMPEQ*/PCMPGT*`, `PSHUFD/PSHUFHW/PSHUFLW`, `PACK*`, `PUNPCK*`, `PINSRW/PEXTRW`, `PMOVMSKB`, `MASKMOVDQU`, `MOVD/MOVQ`, `MOVSHDUP/MOVSLDUP/MOVDDUP`, `LDDQU`, `HADD/HSUB`, `PABS*`, `PSHUFB`, `PALIGNR`, `MONITOR/MWAIT`, and `PMOVSX/PMOVZX`.

**Dependencies**

This file depends heavily on X86 TableGen infrastructure defined elsewhere: instruction base classes such as `I`, `SI`, `PI`, `PDI`, `VPSI`, `VPDI`, `S3I`, `SS38I`, `SS48I`; encoding decorators such as `TB`, `PD`, `XS`, `XD`, `VEX`, `VVVV`, `VEX_L`, `VEX_LIG`, `WIG`, `REX_W`; register classes such as `VR128`, `VR256`, `FR32`, `FR64`, `GR32`, `GR64`; memory operands such as `f128mem`, `i128mem`, `ssmem`, `sdmem`; predicates such as `UseSSE1`, `UseSSE2`, `UseSSE3`, `UseSSSE3`, `UseSSE41`, `HasAVX`, `HasAVX2`, `NoVLX`, `NoAVX512`; and scheduling resources such as `SchedWriteFMoveLS`, `SchedWriteVecALU`, `WriteFence`, `WriteLDMXCSR`.

It also relies on SelectionDAG nodes, pattern fragments, and intrinsics such as `X86Movss`, `X86cmps`, `X86any_fcmp`, `X86PAlignr`, `int_x86_sse_ldmxcsr`, and many load/store fragments.

**Integration Role**

The records here feed LLVM TableGen to produce X86 backend instruction metadata used by:

- instruction selection from SelectionDAG patterns;
- MC assembler/disassembler encoding and aliases;
- scheduler/resource modeling;
- register allocation constraints for destructive SSE two-address forms;
- AVX three-address alternatives;
- execution-domain selection and later domain-fixing passes;
- pseudo expansion such as zero constants through `V_SET0`, `AVX_SET0`, and `FsFLD0*`.

The file also encodes nuanced ABI/tooling-visible behavior: MXCSR use/defs, EFLAGS defs, memory side effects, exception behavior, alignment-sensitive loads/stores, non-temporal store selection, and assembler compatibility aliases.

**Risks and Sharp Edges**

Predicate ordering and feature gating are high risk. Many definitions split behavior between SSE, AVX, AVX2, AVX512-disabled `NoVLX`, and size-optimized forms. A small predicate change can make the wrong encoding selectable or shadow a later AVX512/VLX definition.

Two-address SSE forms use `Constraints = "$src1 = $dst"` while AVX forms are often three-address. Mixing those up changes register allocation semantics and can introduce invalid code or missed optimizations.

Scalar FP moves and ops have partial-register/high-lane behavior. Several comments explicitly avoid folded memory forms except under `OptForSize` because folding may introduce partial register updates or false dependencies.

`Uses = [MXCSR]`, `Defs = [MXCSR]`, and `mayRaiseFPException = 1` are semantically important for FP conversions/arithmetic. Missing them would misrepresent exception and rounding behavior.

Assembler/disassembler aliases, especially reversed `*_REV` forms and `.s` aliases, are compatibility-sensitive. They affect accepted assembly and disassembly output even when not used for codegen.

Aligned vs unaligned patterns are distinct. Incorrectly mapping `alignedload/alignedstore` to unaligned instructions, or vice versa, can alter fault behavior or performance assumptions.

**Study Notes**

Read this as a pattern-generation file, not normal imperative code. The core structure is: define a parameterized multiclass, instantiate it for SSE/AVX variants, then add explicit `Pat` rules for special DAG shapes.

Track these dimensions for each instruction family: scalar vs packed, FP vs integer execution domain, SSE destructive vs AVX non-destructive, register vs memory form, aligned vs unaligned memory, and whether the instruction is codegen-only or assembler-visible.

The comments are especially useful around zero-vector pseudos, scalar moves, MOVH/MOVL patterns, partial-register update avoidance, and AVX1 integer operations implemented with FP-domain instructions.

### Chunk 2: `chunk-d29e90dddd95-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSSE.td`

This chunk is a large TableGen definition block for X86 SIMD and related scalar instructions, spanning SSE4.1/SSE4.2, AES/SHA/PCLMUL/SSE4A, AVX, AVX2, GFNI, AVX-VNNI, AVX-IFMA, AVX-NE-CONVERT, SM3/SM4, and related codegen patterns. It defines instruction encodings, assembly strings, register/memory forms, SelectionDAG patterns, feature predicates, scheduling classes, implicit register effects, and assembler aliases.

Important symbols and structures:

- `multiclass` templates generate families of instruction forms:
  - `SS41I_extract*`, `SS41I_insert*`, `sse41_fp_unop_*`, `SS48I_binop_rm`, `SS41I_blend_rmi`
  - `SS42I_binop_rm`, `pcmpistrm_SS42AI`, `SS42AI_pcmpestr*`
  - `AESI_binop_rm_int`, `SHAI_binop`, `vpclmulqdq`
  - `avx_broadcast_rm`, `avx2_broadcast`, `avx2_perm`, `avx2_var_shift`, `avx2_gather`
  - `GF2P8MULB_rm`, `GF2P8AFFINE_rmi`, `avx_vnni_rm`, `avx_dotprod_rm`
- Instruction defs use TableGen base classes such as `SS4AIi8`, `SS48I`, `SS428I`, `AVX8I`, `AVX28I`, `AVXAIi8`, `AVX2AIi8`, `AES8I`, `AESAI`, `PCLMULIi8`, `I`, `Ii8`, and `ITy`.
- Feature gating is central:
  - `UseSSE41`, `UseSSE42`, `HasAVX`, `HasAVX2`, `HasF16C`, `HasAES`, `HasSHA`, `HasSHA512`, `HasCRC32`, `HasPCLMUL`, `HasSSE4A`, `HasGFNI`, `HasAVXVNNI`, `HasAVXVNNIINT8`, `HasAVXVNNIINT16`, `HasAVXIFMA`, `HasAVXNECONVERT`, `HasSM3`, `HasSM4`
  - Negative/avoidance predicates such as `NoVLX`, `NoBWI`, `NoDQI`, `NoAVX10_2`, `NoVLX_Or_NoBWI`, `NoVLX_Or_NoVAES`, `NoVLX_Or_NoVPCLMULQDQ`
- Encoding modifiers are heavily used:
  - `VEX`, `VVVV`, `VEX_L`, `VEX_LIG`, `WIG`, `REX_W`, `OpSize16`, `OpSize32`, `TA`, `TB`, `T8`, `PD`, `XS`, `XD`, `NF`, `PL`, `ExplicitVEXPrefix`
- SelectionDAG pattern dependencies include X86-specific nodes and intrinsics:
  - `X86pextrb`, `X86pextrw`, `X86pinsrb`, `X86insertps`, `X86any_VRndScale`, `X86ptest`, `X86testp`, `X86Blendi`, `X86Blendv`, `X86pclmulqdq`, `X86VBroadcast`, `X86VPerm2x128`, `X86VPermv`, `X86VPermi`, `X86GF2P8mulb`, `X86vpdp*`
  - Intrinsics such as `int_x86_sse41_dpps`, `int_x86_sse42_crc32_*`, `int_x86_aesni_*`, `int_x86_sha*`, `int_x86_avx_maskload_*`, `int_x86_avx2_maskstore_*`
- Immediate transforms are ABI/codegen-sensitive:
  - `BlendCommuteImm*`, `BlendScaleImm*`, `BlendScaleCommuteImm*`
  - `PCLMULCommuteImm`
  - `Perm2XCommuteImm`
  - insert/extract helper transforms like `INSERT_get_vinsert128_imm`, `INSERT_get_vperm2x128_commutedimm`, `EXTRACT_get_vextract128_imm`

Integration role:

- This file feeds LLVM TableGen to produce X86 instruction descriptions for encoding/decoding, assembly parsing/printing, instruction selection, scheduling, and MC layer behavior.
- The `Pat` definitions map SelectionDAG nodes, loads/stores, vector inserts/extracts, broadcasts, masked operations, blends, rounds, and crypto/dot-product intrinsics onto concrete X86 instructions.
- The `Sched<[...]>` annotations connect each instruction form to scheduling models, including folded memory variants and read-after-fold behavior.
- `Defs`, `Uses`, `Constraints`, `mayLoad`, `mayStore`, `mayRaiseFPException`, `hasSideEffects`, and implicit operands model machine-level effects such as `EFLAGS`, `MXCSR`, `XMM0`, `EAX/EDX`, `RAX/RDX`, and gather mask writeback.

Risks and sharp edges:

- Predicate interactions are easy to break. Many AVX forms are intentionally disabled when AVX-512VL/BWI/DQI/VAES/VPCLMUL alternatives should win.
- Commutable patterns with memory operands depend on exact immediate transforms; a wrong mask transform silently changes semantics.
- Several instructions have implicit operands, especially `XMM0` for SSE blend/SHA forms and `EFLAGS` for test/string instructions.
- Rounding instructions read `MXCSR` and may raise FP exceptions; these properties matter for optimization legality.
- Masked gather definitions use early-clobber and tied mask writeback constraints, which are critical for register allocation.
- Some integer operations are intentionally emitted through FP-domain instructions under AVX1, relying on later domain-fixing passes.
- The chunk contains duplicate-looking pattern blocks for some vector widths, notably repeated `v16i8/v32i8` insert/extract lowering entries; these may be deliberate or historical but deserve caution when editing.

Study notes:

- Read suffixes as forms: `rr`, `rm`, `rri`, `rmi`, `mri`, `mr`, `Y*` usually means 256-bit YMM form.
- `Constraints = "$src1 = $dst"` marks legacy two-address SSE encodings; VEX/AVX forms usually use separate destination and sources.
- `memop` vs `load` matters: legacy SSE patterns often use `memop*` fragments, while AVX forms usually use explicit `load*`.
- `InstAlias` entries are assembler-facing conveniences and may not participate in codegen patterns.
- When modifying this area, validate both codegen and assembly/disassembly behavior because the same definitions influence instruction selection and MC syntax.
