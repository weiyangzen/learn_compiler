# Research: sources/llvm-project/llvm/test/MC/X86/validate-inst-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/validate-inst-intel.s`
Purpose: Intel-syntax negative validation for `int` out-of-range immediates and invalid memory operands to `loop/loope/loopne/jrcxz/jecxz/jcxz`. Important symbols: `WORD PTR [SYM+4]`, `BYTE PTR [128]`, `XMMWORD PTR [0]`. Integration role: checks that these branch/string-style mnemonics reject memory operands used only for size hints in other contexts; risk is over-permissive Intel parsing.
