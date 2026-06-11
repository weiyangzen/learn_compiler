# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/addw.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/addw.s`
Purpose: broad coverage for LASX widening add instructions, including even/odd lane selection and signed/unsigned/source-type-qualified variants like `xvaddwev.*`, `xvaddwod.*`, and forms such as `.hu.bu.b`. Role: guards a dense region of mnemonic-to-encoding mapping with many suffix combinations. Risk/study note: this file is mainly taxonomy coverage; semantic correctness beyond encode/decode is out of scope.
