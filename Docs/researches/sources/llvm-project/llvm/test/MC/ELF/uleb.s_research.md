# Research: sources/llvm-project/llvm/test/MC/ELF/uleb.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/uleb.s`
Purpose: checks unsigned LEB128 byte encodings, including multiple values on one directive line. It is target-independent encoding coverage mirrored on ELF and Mach-O; risk is off-by-one continuation-bit logic at `127/128` and `16383/16384`.
