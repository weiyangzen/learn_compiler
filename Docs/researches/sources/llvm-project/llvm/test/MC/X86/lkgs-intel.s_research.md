# Research: sources/llvm-project/llvm/test/MC/X86/lkgs-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/lkgs-intel.s`
Purpose: Intel-syntax counterpart of `lkgs-att.s`, ensuring parser and printer agree on `word ptr` forms and the same encodings. Important config: `-x86-asm-syntax=intel -output-asm-variant=1`. Integration role: syntax-parity coverage for a newer instruction; risk is Intel operand-order or memory-rendering drift.
