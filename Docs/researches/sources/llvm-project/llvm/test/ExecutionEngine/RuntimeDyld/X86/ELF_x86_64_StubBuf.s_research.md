# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86_64_StubBuf.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86_64_StubBuf.s`
Purpose: checks code-section allocation sizing for a Mach-O-produced object consumed by RuntimeDyld in ELF mode. Important symbol `_f` calls external `_g` three times; the `CHECK` line expects `allocateCodeSection(Size = 42, Alignment = 16, SectionName = __text)`, so the real subject is stub-buffer/accounting behavior. Dependencies/integration: `llvm-mc` assembles Mach-O syntax, `llvm-rtdyld -print-alloc-requests` plus `-dummy-extern _g=196608` drives the test. Risks/study notes: verifies allocation request shape, not resolved-call execution.
