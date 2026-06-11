# Research: sources/llvm-project/llvm/test/MC/X86/usermsr-64-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/usermsr-64-att.s`
Purpose: covers user-mode MSR instructions `urdmsr` and `uwrmsr` in both immediate-indexed and register-indexed forms. Important symbols: `%r9` used as both data and MSR-selector register, and immediates `$123`. Integration role: tests new mnemonic family with two operand-shape classes; risk is mixing it with kernel MSR instructions or swapping operand classes.
