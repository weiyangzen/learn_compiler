# Research: sources/llvm-project/llvm/test/MC/Mips/invalid-instructions-spellcheck.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/invalid-instructions-spellcheck.s`
Tests the mnemonic spell checker in different ISA/CPU configurations: microMIPS R2, microMIPS R6, and plain MIPS32R6. It validates when no suggestion should appear, when one or several close candidates should appear, and that the suggestion set is filtered by target-valid instructions (`swk` suggestions differ between R2/R6). Integration role is diagnostic usability with architecture-aware candidate pruning.
