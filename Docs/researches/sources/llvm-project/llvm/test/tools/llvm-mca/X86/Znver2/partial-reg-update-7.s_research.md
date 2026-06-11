# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-7.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/partial-reg-update-7.s`
This verifies the opposite rule: a 32-bit write zero-extends and therefore should not carry a false dependency on the 64-bit super-register. The sequence `imulq %rax,%rcx`, `addl %edx,%ecx`, `addq %rcx,%rdx` is expected to complete in 9 cycles with normal chaining from the explicit `%rcx` producer, not an extra partial-register stall. It is a guardrail for correct x86 width semantics in the Znver2 model; study note: compare directly against the earlier `%ax/%bx/%cx/%dx` tests.
