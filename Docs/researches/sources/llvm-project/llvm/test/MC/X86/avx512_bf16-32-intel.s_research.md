# Research: sources/llvm-project/llvm/test/MC/X86/avx512_bf16-32-intel.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16-32-intel.s`
- Purpose: Intel-syntax mirror of the 32-bit BF16 encoding coverage.
- Key coverage: same instruction family as the AT&T variant, but with Intel operand order and memory spellings like `zmmword ptr [...]` and `dword ptr [...] {1to16}`.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1` on `i686-unknown-unknown`.
- Dependencies: tests the same encoder paths plus Intel parser/printer normalization.
- Integration role: guards against syntax-specific regressions where AT&T still works but Intel parsing or pretty-printing drifts.
- Risks/study notes: compare directly with the AT&T file to study operand-order inversion and broadcast spelling differences.
