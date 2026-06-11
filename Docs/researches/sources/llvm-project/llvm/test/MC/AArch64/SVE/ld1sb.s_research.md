# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb.s`
Positive encode/disassemble test for general `ld1sb` forms accepted with both `+sve` and `+sme`. Important visible cases are alias spellings (`z0.h` vs `{ z0.h }`), base `[x0]`, `mul vl` offsets, and scalar+scalar addressing (`[sp, x0]`, `[x10, x21]`); the risk is tight coupling to byte encodings and canonical disassembly spelling.
