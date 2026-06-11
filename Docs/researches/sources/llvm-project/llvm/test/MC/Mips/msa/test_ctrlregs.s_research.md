# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_ctrlregs.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_ctrlregs.s`
- Purpose/coverage: encoding checks for MSA control-register moves `cfcmsa` and `ctcmsa`, verifying both named control registers (`$msair`, `$msacsr`, etc.) and numeric aliases.
- Notes: This file is effectively the mapping table for MSA control register names to encoded selectors. It is useful when debugging register-name tables rather than instruction logic.
