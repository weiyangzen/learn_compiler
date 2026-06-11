# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st3b.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3b.s`
Positive regression for `st3b` encodings under `+sve/+sme`, covering register-offset, plain-base, and `mul vl` addressing. Important visible behavior is objdump collapsing contiguous triples to `{ zA.b - zC.b }`; this file integrates as the canonical encoder/disassembler check for structured three-byte stores.
