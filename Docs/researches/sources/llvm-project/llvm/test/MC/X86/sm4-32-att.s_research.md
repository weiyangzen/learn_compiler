# Research: sources/llvm-project/llvm/test/MC/X86/sm4-32-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm4-32-att.s`
Purpose: AT&T 32-bit coverage for SM4 key and round instructions in both `ymm` and `xmm` widths, with register and memory sources. Important displacement boundaries differ by width (`4064/-4096` for `ymm`, `2032/-2048` for `xmm`). Integration role: checks tuple-type-dependent displacement scaling and opcode forms; risk is using the wrong disp8 scaling for lane width.
