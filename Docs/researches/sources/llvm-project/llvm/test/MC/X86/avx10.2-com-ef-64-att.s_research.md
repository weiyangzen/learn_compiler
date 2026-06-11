# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-64-att.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-64-att.s`
- Purpose: 64-bit AT&T-syntax encoding checks for AVX10.2 `vcomx*`/`vucomx*` compare instructions.
- Important configuration: `-triple x86_64 --show-encoding`; uses high registers (`%xmm22/%xmm23`, `%r8/%r14`) and RIP-relative addressing, which specifically stress 64-bit EVEX register extension bits.
- Important symbols: same scalar compare/unordered-compare family as the 32-bit files, including `{sae}` register forms.
- Coverage pattern: high-register encodings, RIP-relative memory, scaled-index forms, and signed boundary displacements for 16/32/64-bit element sizes.
- Dependencies/integration role: checks that 64-bit operand/address encodings and EVEX.R/X/B/R' related bits are correct for these new compare forms.
- Risks/study notes: because the file uses mostly one destination/source register pair, it is good for extension-bit coverage but not for exhaustive ModRM permutations.
