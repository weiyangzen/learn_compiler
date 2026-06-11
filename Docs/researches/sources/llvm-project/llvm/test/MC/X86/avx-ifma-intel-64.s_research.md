# Research: sources/llvm-project/llvm/test/MC/X86/avx-ifma-intel-64.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-ifma-intel-64.s`
Purpose: 64-bit Intel-syntax AVX-IFMA regression covering `vpmadd52huq` and `vpmadd52luq`. Important coverage includes high vector registers, high base/index GPRs (`r8`, `r14`), RIP-relative memory, and width-sensitive displacement cases, all rendered in Intel syntax. Dependencies/configuration mirror the AT&T 64-bit file but with `-x86-asm-syntax=intel -output-asm-variant=1`. Integration role: checks that Intel-syntax parsing and pretty-printing preserve the same IFMA VEX encodings in 64-bit mode. Risks/study notes: useful for studying register-extension effects in VEX bytes and Intel notation for RIP-relative and scaled-index forms.
