# Research: sources/llvm-project/llvm/test/MC/X86/lwp-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/lwp-att.s`
Purpose: dual-mode LWP coverage for `i686` and `x86_64`, especially how 32-bit-address memory operands in 64-bit mode acquire an address-size prefix `0x67`. Important config: paired `CHECK-X86`/`CHECK-X64` expectations. Integration role: checks mode-sensitive addressing, not just opcodes; risk is missing `0x67` in x86_64 or accidental mode divergence.
