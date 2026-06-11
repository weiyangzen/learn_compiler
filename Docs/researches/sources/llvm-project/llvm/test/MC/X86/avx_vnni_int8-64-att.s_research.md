# Research: sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-64-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni_int8-64-att.s`
Purpose: 64-bit AT&T coverage for AVX-VNNI-INT8 encoding on `x86_64`, including RIP-relative addressing. Important symbols/config: high registers (`%ymm14/%ymm13/%ymm12`), XMM/YMM variants, and 64-bit addressing forms such as `%rip`, `%r8,%rax,4`, and scaled `%rbp`. Integration role: exercises VEX prefix generation plus 64-bit ModRM/SIB handling; risk/study note: coverage is broad on addressing, but only for MC encoding and pretty-printing.
