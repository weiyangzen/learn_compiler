# Research: sources/llvm-project/llvm/test/MC/X86/avx512-intel-errors.s

Source group: `group-006974-c4fc4a21748a`
Grouped report: `Docs/researches/groups/group-006974-c4fc4a21748a_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512-intel-errors.s`
This is a negative assembler test for LLVM MC’s X86 Intel-syntax parser, specifically AVX-512 operand decorator validation. The `// RUN:` line drives `llvm-mc` with `-triple x86_64-unknown-unknown`, `-x86-asm-syntax=intel`, and `-output-asm-variant=1`, then pipes stderr into `FileCheck`; the test passes only if assembly fails and the expected diagnostics appear.

Important symbols and cases are the invalid `vfmsub213ps` and `vpcmpltd` forms. The file encodes two syntax rules: destination decorators must appear in a strict order around the destination register (`{kN}` before `{z}` / rounding controls placement validation), and `k0` is forbidden as an AVX-512 write mask. The expected diagnostics are matched literally with `// CHECK:` lines such as “Expected an op-mask register at this point” and “Register k0 can't be used as write mask”.

Dependencies are limited to LLVM’s MC assembler front end, X86 AVX-512 parsing/diagnostic logic, and the `FileCheck` test harness. Its integration role is regression coverage for Intel-syntax error reporting, making sure parser behavior and human-facing messages stay stable when X86 operand-decoration parsing changes.

Risks: this test is intentionally brittle to exact diagnostic wording, so harmless message text changes will break it; it also checks only a small set of invalid decorator orderings rather than the full AVX-512 decorator matrix. Study note: the core parser invariant visible here is “only opmask/zeroing decorators may immediately follow the destination,” and `k0` is treated specially as not usable for write masking.
