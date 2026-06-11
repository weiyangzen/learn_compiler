# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/dot.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/dot.s`
- Purpose: positive encoding/disassembly coverage for SVE2p3/SME2p3 `sdot` and `udot`, both plain and indexed.
- Important symbols/configuration: covers representative registers, lane indices `0`, `1`, and `7`, and `movprfx` interaction cases.
- Dependencies/integration: uses the standard MC/object/objdump/re-encoding harness and missing-feature fallback to `<unknown>`.
- Risks/study notes: the file shows opcode-family separation between signed and unsigned dot products and between indexed and non-indexed encodings.
