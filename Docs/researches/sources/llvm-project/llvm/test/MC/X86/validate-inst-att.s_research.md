# Research: sources/llvm-project/llvm/test/MC/X86/validate-inst-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/validate-inst-att.s`
Purpose: negative operand-range validation for AT&T `int`, `inb`, and `outb` immediates. Important values: `65535` and `-129`, which exceed byte range. Integration role: frontend semantic validation; risk is truncating out-of-range immediates instead of rejecting them.
