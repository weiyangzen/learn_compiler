# Research: sources/llvm-project/llvm/test/MC/ELF/many-instructions.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/many-instructions.s`
Assertion-enabled stress test for internal MC fragment sizing with many `movabsq $foo, %rax` instructions, checking `-debug-only=mc-dump` stats. It is about backend data-structure sizing and fragment splitting, not ELF layout visible to normal users.
