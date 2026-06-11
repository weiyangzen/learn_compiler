# Research: sources/llvm-project/llvm/test/MC/X86/rand-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/rand-att.s`
Purpose: encoding coverage for `rdrand` and `rdseed` across 16/32/64-bit register widths and extended registers. Important symbols: `%ax/%eax/%rax/%r11w/%r11d/%r11`. Integration role: width-driven opcode/REX handling for random-number instructions; risk is bad REX.W or register-bank encoding.
