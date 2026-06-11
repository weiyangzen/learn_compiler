# Research: sources/llvm-project/llvm/test/MC/Mips/expr1.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/expr1.s`
Expression parser test for instruction operands in standard and microMIPS modes. It checks arithmetic folding, nested parentheses, `%lo/%hi` around expressions involving `foo`, and error handling under `ERR` for malformed reloc-expression syntax. Integration role is parser/fixup formation correctness for expression-valued immediates, not relocation semantics in object files.
