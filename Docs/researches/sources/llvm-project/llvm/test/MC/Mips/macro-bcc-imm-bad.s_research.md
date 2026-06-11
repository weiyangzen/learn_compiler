# Research: sources/llvm-project/llvm/test/MC/Mips/macro-bcc-imm-bad.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-bcc-imm-bad.s`
- Purpose/config/deps/integration: Negative state-machine test for compare-against-immediate branch macros, using `.set noat`, `.set at`, `.set noreorder`, and `.set nomacro`. `blt $a2, 16, foo` must fail without `$at`, then later emit exactly one macro-expansion warning when macros are disabled but still required.
- Risks/study notes: This is sensitive to assembler state interactions and warning de-duplication behavior. It documents that these pseudo branches depend on assembler temporary register availability.
