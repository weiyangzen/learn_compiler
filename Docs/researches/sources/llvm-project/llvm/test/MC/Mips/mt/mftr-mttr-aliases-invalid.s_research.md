# Research: sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases-invalid.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases-invalid.s`
- Purpose/coverage: negative operand and immediate-range tests for MT alias instructions, checking invalid memory operands, extra operands, wrong register classes, and 3-bit immediate bounds for `mftc0`.
- Notes: This is the main correctness guard for alias validation, complementing the wrong-error file. Good study point: aliases map to raw `mftr`/`mttr` fields but keep their own operand-shape rules.
