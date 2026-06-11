# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid.s`
Broad malformed-operands suite for instructions that otherwise belong to `mips32r6`. It checks immediate range validation (`align`, `aui`, `break`, `cache`, `pref`, `sync`, `lsa`, coprocessor selectors), register-number validation, memory-offset width, `jalr.hb` source/destination restrictions, branch operand bans (`$zero`, identical registers), and branch target range/alignment rules; it also contains FIXME-disabled checks for unresolved predicate-hierarchy issues. Integration role is diagnostic quality rather than encoding, and the main risk is high maintenance cost due to line-sensitive stderr matching across many unrelated parser rules.
