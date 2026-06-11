# Research: sources/llvm-project/llvm/test/MC/X86/avx5124fmaps-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx5124fmaps-att.s`
- Purpose: MC regression for AVX-512 4FMAPS AT&T syntax encoding and diagnostic behavior.
- Key coverage: `v4fmaddps`, `v4fmaddss`, `v4fnmaddps`, `v4fnmaddss`; plain, `{k1}`, and `{k1} {z}` forms; memory source only.
- Important configuration: `llvm-mc -triple x86_64-unknown-unknown --show-encoding`; separate `stderr` capture verified with `CHECK-STDERR`.
- Notable behavior: last block checks warnings when the second source register is not the canonical start of the implicit 4-register source group, while still accepting and encoding the instruction.
- Integration role: locks down both EVEX byte emission and assembler UX for grouped-register AVX-512 instructions.
- Risks/study notes: very sensitive to wording of warnings and printer formatting; useful file for understanding LLVM’s handling of implicit register bundles in X86 MC.
