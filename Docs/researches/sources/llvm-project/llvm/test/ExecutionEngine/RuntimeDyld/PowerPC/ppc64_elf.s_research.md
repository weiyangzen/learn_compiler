# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc64_elf.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc64_elf.s`
Purpose: PPC64 RuntimeDyld call-stub test for global-entry-point calls across TOCs. `bar` sets up TOC, calls external `foo`, and checks inspect stub instructions to ensure pieces of `foo_gep` are loaded, plus the branch displacement points to the stub. Dependency is the helper module exposing `foo_gep`. Integration role: validates PPC64 ABIv2 call stubs in RuntimeDyld. Risk: stub-byte checks are architecture- and implementation-specific.
