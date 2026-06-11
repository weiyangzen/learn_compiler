# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-x86_32.s

Source group: `group-007161-32c52a69de34`
Grouped report: `Docs/researches/groups/group-007161-32c52a69de34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-x86_32.s`
Purpose and integration: i686-only regression for legacy/mostly-obsolete x86 instructions under the Znver2 model. It ensures the 32-bit triple still has defined `llvm-mca` behavior for oddball opcodes.

Important symbols/configuration: `RUN` switches to `-mtriple=i686-unknown-unknown`; coverage includes `aaa`, `aad`, `aam`, `aas`, `bound`, `daa`, `das`, `into`, `leave`, and `salc`. Many are marked with latency `100` and some with side effects.

Dependencies: depends on 32-bit mode parsing/printing and on the Znver2 model carrying entries even for archaic instructions that are rare or invalid in long mode.

Risks and study notes: most instructions are clearly placeholder-modeled rather than performance-tuned, so this file primarily protects instruction-table completeness and side-effect classification. `leave` is the only entry with a nontrivial resource split, showing AGU plus ALU usage from its implicit stack memory access; `salc` is modeled as a simple ALU-side-effecting instruction.
