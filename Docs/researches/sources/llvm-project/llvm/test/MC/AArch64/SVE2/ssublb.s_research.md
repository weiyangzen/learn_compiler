# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublb.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublb.s`
Purpose: positive encoding/disassembly coverage for widening signed subtract-bottom `ssublb` from `.b->.h`, `.h->.s`, and `.s->.d`. Dependencies are the standard `llvm-mc`/`llvm-objdump`/`FileCheck` pipeline; risks are mostly brittle byte encodings and exact feature-gate text for `sve2 or sme`.
