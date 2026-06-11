# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublt.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublt.s`
Purpose: positive test for widening signed subtract-top `ssublt` forms and encodings. Standard MC/objdump/FileCheck dependencies apply; study note is that bottom/top variants differ only by opcode bits, so these literals are useful when reading the encoding layout.
