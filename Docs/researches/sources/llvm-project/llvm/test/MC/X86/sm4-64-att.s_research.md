# Research: sources/llvm-project/llvm/test/MC/X86/sm4-64-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm4-64-att.s`
Purpose: x86_64 AT&T SM4 coverage for `ymm` and `xmm` widths, using high registers `%ymm12/%ymm13/%xmm12/%xmm13`, RIP-relative addressing, and width-specific displacement ranges. Integration role: validates VEX register extensions plus tuple scaling in long mode; risk is incorrect VEX.vvvv or disp8 scaling.
