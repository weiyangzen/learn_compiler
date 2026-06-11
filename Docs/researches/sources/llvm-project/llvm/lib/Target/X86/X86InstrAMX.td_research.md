# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrAMX.td

Source group: `group-006620-f60f99d7e7ae`
Grouped report: `Docs/researches/groups/group-006620-f60f99d7e7ae_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrAMX.td`
- Purpose: TableGen definitions for Intel AMX tile instructions and related AMX INT8/BF16/FP16/COMPLEX/FP8/TF32/AVX512 interop operations, including many pseudo instructions used before final lowering.
- Important symbols/configuration:
  - `AMX_TILE_COMMON`: core tile config/load/store ops (`LDTILECFG`, `STTILECFG`, `TILELOADD`, `TILELOADDT1`, `TILESTORED`) parameterized by EVEX/EGPR support.
  - Real tile ops like `TILERELEASE`, `TILEZERO`, `TDPBSSD/TDPBSUD/TDPBUSD/TDPBUUD`, `TDPBF16PS`, `TDPFP16PS`, `TCMMIMFP16PS`, `TCMMRLFP16PS`, `TMMULTF32PS`.
  - FP8 cluster via `AMX_FP8_BASE` and `TDPBF8PS` / `TDPBHF8PS` / `TDPHBF8PS` / `TDPHF8PS`.
  - Load-row/state movement helpers: `TILELOADDRS`, `TCVTROWD2PS`, `TCVTROWPS2*`, `TILEMOVROW`.
  - Heavy pseudo layer: `P*V` RA pseudos with extra `GR16` operands, plus `usesCustomInserter = 1` pseudos taking `u8imm` tile IDs and lowered later in `X86ISelLowering.cpp`.
- Dependencies: AMX feature predicates (`HasAMXTILE`, `HasAMXINT8`, `HasAMXBF16`, `HasAMXFP16`, `HasAMXCOMPLEX`, `HasAMXFP8`, `HasAMXMOVRS`, `HasAMXAVX512`, `HasAVX10_2`, `HasEGPR`, `In64BitMode`), tile register class `TILE`/`TMM0..7`, generic X86 encodings (`VEX`, `EVEX`, `T8`, map/prefix flags), and many `int_x86_*` intrinsics.
- Integration role: this is the declarative center of AMX instruction exposure in LLVM X86 backend. It binds ISA features to encodings, ties tile-destination constraints, defines scheduling class `WriteSystem`, and provides the pseudo/selection boundary for register allocation and custom lowering.
- Risks:
  - Many ops are only partially represented here; correctness depends on custom inserters and lowering elsewhere.
  - Tile ops often mark all tile registers as defs or use tied operands, so RA/liveness mistakes would be costly.
  - Feature gating is dense; incorrect predicate combinations could expose unsupported encodings or miss EGPR/EVEX variants.
  - Several comments say “Pseudo instruction for RA” or “translated in X86ISelLowering.cpp”; this file alone is insufficient to understand final expansion.
- Study notes:
  - Separate real encodings from pseudos first.
  - The `...V` pseudos usually carry hidden shape/state operands through RA.
  - AMX AVX512 bridge ops (`TCVTROWD2PS`, `TCVTROWPS2*`, `TILEMOVROW`) are a distinct sub-area worth tracing independently.
