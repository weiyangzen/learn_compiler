# Research: sources/llvm-project/llvm/test/MC/X86/apx/idiv-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/idiv-intel.s`
- Purpose: Intel-syntax equivalent of APX `idiv` testing for unary operand forms with `{evex}` and `{nf}`.
- Important details: It validates typed memory operand printing and exact encoding parity with the AT&T file. Integration role is straightforward Intel front-end parity; risk is low and mostly shared with `div-intel.s`.
