# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/fmops.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmops.s`
- Purpose: positive MC test for SME `fmops`, covering widening `z*.h -> za*.s` and non-widening `z*.s -> za*.s` forms.
- Important symbols/config: `RUN` lines check assembly encoding, SME feature gating (`-mattr=+sme`), objdump round-trip, and unknown-disassembly when SME is disabled.
- Dependencies/integration: relies on `llvm-mc`, `llvm-objdump`, `FileCheck`, and the AArch64 SME instruction matcher/disassembler.
- Risks/study notes: coverage is value-matrix style, so it validates many bitfield combinations but not operand rejection; useful pattern: widening uses opcode byte `0x81`, single-precision non-widening uses `0x80`.
