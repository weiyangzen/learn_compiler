# Research: sources/llvm-project/llvm/test/MC/X86/usermsr-64-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/usermsr-64-intel.s`
Purpose: Intel-syntax mirror for user MSR instructions, checking `urdmsr r9, 123`, `urdmsr r9, r9`, `uwrmsr 123, r9`, `uwrmsr r9, r9`. Integration role: syntax parity for the same family; risk is operand-order bugs between immediate and register forms.
