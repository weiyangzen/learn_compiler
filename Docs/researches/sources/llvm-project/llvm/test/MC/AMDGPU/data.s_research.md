# Research: sources/llvm-project/llvm/test/MC/AMDGPU/data.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/data.s`
Purpose: disassembler fallback test that unknown opcodes print as `.long`, and trailing non-word-aligned bytes as `.byte`.
Important symbols/configuration: intentionally injects `0xabadc0de`/`d1`..`d4` plus `0x0a 0x0b 0x0c`.
Dependencies/integration: object disassembly heuristics in `llvm-objdump`, not assembler parsing.
Risks/study notes: important for robust disassembly of corrupted or future ISA blobs without mis-decoding garbage.
