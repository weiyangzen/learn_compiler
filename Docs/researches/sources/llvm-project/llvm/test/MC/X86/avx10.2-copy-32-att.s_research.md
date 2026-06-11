# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-32-att.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-32-att.s`
- Purpose: 32-bit AT&T-syntax encoding checks for narrow copy/move instructions `vmovd` and AVX10.2 `vmovw`.
- Important configuration: `-triple i386 --show-encoding`; `vmovd` still uses VEX bytes, while `vmovw` uses EVEX, so the file spans two encoding families.
- Important symbols: load and store forms of `vmovd` and `vmovw`, with explicit memory/register directionality expressed by operand order.
- Coverage pattern: large indexed addresses, base-only, scaled-index-only, and boundary displacements; `vmovw` adds byte-optimized displacements like `254` and `-256`.
- Dependencies/integration role: regression coverage for operand-direction handling and for coexistence of legacy/VEX and new EVEX move forms in the assembler.
- Risks/study notes: there is no register-to-register coverage here; focus is memory transfer encoding. The mixed VEX/EVEX presence makes this file useful when studying how AVX10.2 extends older move families rather than replacing them uniformly.
