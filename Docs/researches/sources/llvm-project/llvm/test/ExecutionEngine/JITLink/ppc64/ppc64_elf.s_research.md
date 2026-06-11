# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64_elf.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64_elf.s`
Purpose: verifies PPC64 ELF function-call handling when crossing TOC domains. `bar` uses explicit TOC recovery via `.Lfunc_toc0`, calls external `foo`, and `jitlink-check` asserts both the synthesized GOT entry contents and that the call relocates to a stub rather than directly to `foo`. Dependency is `Inputs/ppc64_elf_module_b.s`, which exposes `foo_gep`; integration role is checking that JITLink resolves global-entry-point calls correctly. Risk/study note: the test is narrowly about call-stub/GOT behavior, not full callee semantics.
