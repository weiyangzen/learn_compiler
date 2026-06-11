# Research: sources/llvm-project/llvm/test/MC/X86/avx_vnni-64-intel.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni-64-intel.s`
- Purpose: Intel-syntax companion to the 64-bit AVXVNNI AT&T file.
- Important configuration: uses typed Intel memory operands, RIP-relative loads, and `{vex}` spellings for the four dot-product instructions.
- Dependencies/integration: Intel parser, AVXVNNI feature gate, VEX encoder.
- Integration role: keeps the Intel frontend aligned with the 64-bit AT&T AVXVNNI coverage.
- Risks/study notes: compare directly with the AT&T version to separate operand-order issues from encoding issues.
