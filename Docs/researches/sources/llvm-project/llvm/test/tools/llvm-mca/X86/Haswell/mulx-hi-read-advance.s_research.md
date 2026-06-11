# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/mulx-hi-read-advance.s

Source group: `group-007112-e31957bf56f0`
Grouped report: `Docs/researches/groups/group-007112-e31957bf56f0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/mulx-hi-read-advance.s`
- Purpose: regression for incorrect high-half latency modeling on RM variants of `MULX` (`PR51495` noted in comments).
- Important configuration: `-timeline -iterations=1`; two isolated regions, one `mulxl` and one `mulxq`, each followed by `add` using the low result.
- Important symbols/patterns: `mulxl (%rdi), %eax, %ecx` / `mulxq (%rdi), %rax, %rcx` then `add %eax,%eax` / `add %rax,%rax`. The follow-up `add` is the observable consumer used to confirm when the low result becomes ready.
- Dependencies/integration: targets read-advance / result-latency modeling for BMI2 multiply outputs in Haswell’s scheduler description.
- Risks: `MULX` has separate low/high outputs, and width-specific uOp counts differ (`5` vs `4` here). A bug in output-latency assignment can leave aggregate stats mostly plausible while breaking dependency timing.
- Study notes: the timeline shows the `add` waiting deep into the `mulx*` execution window, so this file is about operand-ready timing, not just total latency.
