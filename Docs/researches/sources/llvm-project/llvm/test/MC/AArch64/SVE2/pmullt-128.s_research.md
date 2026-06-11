# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-128.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullt-128.s`
Purpose: positive encode/decode coverage for `pmullt z*.q, z*.d, z*.d` across alternate AES feature spellings. Integration role is feature-alias regression coverage for the top-half 128-bit polynomial multiply. Study note: compare its bytes with `pmullb-128.s` to isolate the top-vs-bottom opcode delta.
