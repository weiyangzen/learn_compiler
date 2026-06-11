# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-64-intel.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-64-intel.s`
- Purpose: Intel-syntax counterpart for 64-bit AVX10.2 `vcomx*` and `vucomx*` instruction encoding tests.
- Important configuration: `-triple x86_64 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Important symbols: identical instruction family to the AT&T 64-bit file; typed memory operands make element-width intent explicit.
- Coverage pattern: high XMM and GPR registers, RIP-relative addressing, large positive displacements, negative scaled-index-only forms, and `{sae}` spelling in Intel syntax.
- Dependencies/integration role: validates Intel parser behavior for the same backend encoding space, especially size keywords and operand ordering.
- Risks/study notes: useful as a parser regression test, but like the AT&T version it is positive-only and does not check rejection of malformed SAE or memory combinations.
