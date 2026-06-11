# Research: sources/llvm-project/llvm/lib/Target/X86/X86ReplaceableInstrs.def

Source group: `group-006628-99c95bcb5c0f`
Grouped report: `Docs/researches/groups/group-006628-99c95bcb5c0f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ReplaceableInstrs.def`
- Purpose: data tables listing opcode families that can be swapped across packed single, packed double, and packed integer domains, plus AVX2/AVX512/masked/blend specializations.
- Important symbols/configuration:
  - Macro-generated static arrays: `ReplaceableInstrs`, `ReplaceableInstrsAVX2`, `ReplaceableInstrsFP`, `ReplaceableInstrsAVX2InsertExtract`, `ReplaceableBlendInstrs`, `ReplaceableBlendAVX2Instrs`, `ReplaceableInstrsAVX512`, `ReplaceableInstrsAVX512DQ`, `ReplaceableInstrsAVX512DQMasked`, `ReplaceableCustomAVX512LogicInstrs`.
  - Table column meaning is encoded by comments: most are `{PackedSingle, PackedDouble, PackedInt}`, AVX512 tables add separate integer-64 and integer-32 columns.
  - `INSTRUCTION_LIST_END` is used in FP-only two-domain tables where no integer equivalent exists.
- Dependencies visible here:
  - Depends on `X86::` opcode enums generated elsewhere.
  - Intended for inclusion from C++ code; no standalone logic here.
- Integration role:
  - Backend consumers can map semantically similar instructions across domains without hardcoding many switch statements.
  - Supports domain reassignment/custom-domain optimizations, especially SSE/AVX/AVX512 instruction rewrites and EVEX↔VEX logic handling.
- Risks:
  - This file is pure table data, so correctness depends on exact opcode alignment across columns.
  - Duplicate-looking entries and large masked AVX512 tables are easy to edit incorrectly.
  - Comments explicitly warn some tables are only for custom domain methods.
- Study notes:
  - Best read together with the pass or helper that includes it; by itself it tells you the rewrite vocabulary, not the rewrite policy.
  - The split between generic AVX512 and `CustomAVX512LogicInstrs` suggests separate optimization phases or legality rules.
