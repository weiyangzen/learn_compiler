# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-7.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/partial-reg-update-7.s`
- Purpose: verifies that a 32-bit write breaks false dependence on the corresponding 64-bit register by zero-extending the upper half.
- Important symbols/configuration: `imulq %rax,%rcx`, `addl %edx,%ecx`, `addq %rcx,%rdx`; one iteration, no resource-pressure dump.
- Dependencies: x86 width semantics in `llvm-mca`, especially zero-extension of 32-bit GPR writes on x86-64.
- Integration role: guards against modeling `%ecx` as a partial write that would falsely depend on stale high 32 bits of `%rcx`.
- Risks: if a generic partial-register rule is applied too broadly, `addl` could be serialized for the wrong reason even though the architectural zero-extension should make it clean.
- Study notes: the chain is still serial, but only because of true data flow through `%rcx`; the test comment clarifies the false dependency that must not be introduced.
