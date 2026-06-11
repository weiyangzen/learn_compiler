# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-7.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-7.s`
- Purpose: negative test showing that 32-bit writes clear upper bits and therefore do not carry false dependence on the 64-bit parent register.
- Configuration: `-iterations=1 -resource-pressure=false -timeline`.
- Sequence:
  - `imulq %rax, %rcx`
  - `addl %edx, %ecx`
  - `addq %rcx, %rdx`
- Important checks:
  - `imulq` remains `2` uOps, latency `4`.
  - `addl %edx, %ecx` is only blocked by true dataflow from `imulq`, not by an extra partial-register merge.
  - Comment documents the rule under test: 32-bit writes zero the high half of the 64-bit register.
- Integration role: complements the other `partial-reg-update*` cases by pinning the exception to the false-dependency rule.
- Risks: if `llvm-mca` stops distinguishing 32-bit zero-extending defs from narrow defs, this test would catch it.
- Study notes: the `%rcx/%ecx` pair is the key architectural boundary here.
