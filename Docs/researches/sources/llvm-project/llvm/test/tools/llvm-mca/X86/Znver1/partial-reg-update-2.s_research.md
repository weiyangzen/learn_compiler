# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-2.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-2.s`
- Purpose: tests Zen 1 partial-register false dependency handling across mixed-width integer ops.
- Configuration: `-mcpu=znver1 -iterations=1 -resource-pressure=false -timeline`.
- Sequence:
  - `imulq %rax, %rbx`
  - `lzcntw %ax, %bx`
  - `addl %ecx, %ebx`
- Important checks:
  - `imulq` is modeled as `2` uOps, `4` cycles latency.
  - `lzcntw` and `addl` each remain `1` uOp, but wait in the timeline (`4.0` and `6.0` queue time).
  - Total is `9` cycles for `3` instructions, showing dependency serialization rather than throughput limitation.
- Dependencies/integration: validates `llvm-mca`’s register dependency logic for a 64-bit def followed by 16-bit and 32-bit writes to overlapping subregisters.
- Risks: easy to regress if Zen partial-register rules or `LZCNT` destination dependency modeling changes.
- Study notes: the key symbol is `%rbx/%bx/%ebx`; the file is about overlap semantics, not arithmetic cost.
