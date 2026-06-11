# Research: sources/llvm-project/llvm/test/MC/X86/lwp-64-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/lwp-64-att.s`
Purpose: tests AMD LWP instructions (`llwpcb`, `slwpcb`, `lwpins`, `lwpval`) in 64-bit AT&T syntax. Important symbols are the immediate-heavy `lwpins/lwpval` examples and the 64-bit register/memory combinations. Integration role: verifies niche opcode tables with immediates embedded after ModRM; risk is operand-class confusion or broken 64-bit encodings.
