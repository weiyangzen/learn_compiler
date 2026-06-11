# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmul.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmul.s`
Purpose: positive MC/disassembly coverage for SVE `fmul` forms: predicated immediate (`#0.5`, `#2.0`), indexed-lane, predicated vector, and unpredicated vector. Important symbols/configuration: shared `RUN` lines drive `llvm-mc`, `llvm-objdump`, `FileCheck`, plus feature gating via `-mattr=+sve`/`+sme` and unknown-decoding checks with `--mattr=-sve`; MOVPRFX sequences explicitly test legal prefix pairing. Integration role: regression guard for AArch64 SVE encoding, pretty-print normalization, feature requirements, and disassembler fallbacks. Risks/study notes: immediate spellings are normalized (`0.500...` -> `0.5`), so printer changes ripple here; this file covers several operand classes, so encoding-table edits can break many checks at once.
