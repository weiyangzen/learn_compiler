# Research: sources/llvm-project/llvm/test/MC/X86/avx-ifma-intel-32.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-ifma-intel-32.s`
Purpose: Intel-syntax counterpart to the 32-bit AVX-IFMA AT&T test. Important symbols are the same two mnemonics, but the file also verifies Intel memory spellings such as `ymmword ptr [esp + 8*esi + 268435456]` and `[2*ebp - 1024]`, along with explicit `{vex}` printing. Dependencies/configuration use Intel parsing via `-x86-asm-syntax=intel -output-asm-variant=1` and `-mattr=+avxifma`. Integration role: guards the Intel parser/printer path so it stays encoding-equivalent to the AT&T path. Risks/study notes: because bytes should match the AT&T version, the main study value is syntax translation and how operand text changes without changing encoding.
