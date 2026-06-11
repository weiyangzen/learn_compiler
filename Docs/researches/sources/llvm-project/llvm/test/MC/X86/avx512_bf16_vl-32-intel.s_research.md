# Research: sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-32-intel.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-32-intel.s`
- Purpose: Intel-syntax mirror for 32-bit BF16 VL instructions.
- Key coverage: same VL instruction matrix with Intel operand order, `xmmword`/`ymmword`/`dword ptr` forms, masking, zeroing, and broadcast.
- Important configuration: Intel syntax plus `i686` addressing.
- Dependencies: same encoder paths as the AT&T variant, with added Intel parser/printer coverage.
- Integration role: prevents VL BF16 regressions that affect only Intel syntax.
- Risks/study notes: useful side-by-side with the AT&T file to understand how LLVM prints the same EVEX VL semantics in both syntaxes.
