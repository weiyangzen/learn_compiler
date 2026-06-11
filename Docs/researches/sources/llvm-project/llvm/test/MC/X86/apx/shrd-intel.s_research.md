# Research: sources/llvm-project/llvm/test/MC/X86/apx/shrd-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shrd-intel.s`
- Purpose: Intel-syntax coverage for APX `shrd`.
- Important symbols/config: matches the AT&T file’s width/count/memory matrix and APX 4-operand forms.
- Dependencies/integration: stresses Intel parser/printer with multi-operand APX extensions.
- Risks: destination-first Intel syntax can hide source/destination swaps in 4-operand forms if not byte-checked; this file does byte-check them.
- Study notes: together with `shld-intel.s`, this shows the APX policy for multi-operand shift-family syntax.
