# Research: sources/llvm-project/llvm/test/MC/SystemZ/regs-good.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/regs-good.s`
Positive counterpart for register parsing and encoding: tests GPR/FPR/access/control register names and numeric aliases, valid even-register-pair rules, memory operand encodings, and `.cfi_offset` register-name mapping with and without `%`. Dependencies include encoder tables, register alias parsing, and CFI register-number mapping; role is pinning canonical encodings and accepted spellings. Study note: duplicated `.cfi_offset` coverage with prefixed/unprefixed names is mainly about parser normalization.
