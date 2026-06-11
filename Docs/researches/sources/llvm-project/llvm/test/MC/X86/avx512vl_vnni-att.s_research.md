# Research: sources/llvm-project/llvm/test/MC/X86/avx512vl_vnni-att.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vl_vnni-att.s`
- Purpose: encoding test for AVX-512VL VNNI dot-product instructions in AT&T syntax: `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds`.
- Important configuration: uses `--show-encoding` on `x86_64`; covers XMM/YMM widths, low and high registers, masked forms with `k2`, and many memory-addressing variants.
- Dependencies/integration: depends on EVEX VNNI instruction definitions, mask operand parsing, and compressed-displacement handling.
- Integration role: validates VL VNNI encoding matrix across width, mask, and register-extension combinations.
- Risks/study notes: this is a large combinatorial regression file; duplicated patterns are deliberate because VNNI bugs often appear only in specific register-bank or width combinations.
