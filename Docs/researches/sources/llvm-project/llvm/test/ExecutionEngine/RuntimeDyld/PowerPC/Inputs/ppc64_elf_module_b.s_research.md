# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/Inputs/ppc64_elf_module_b.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/Inputs/ppc64_elf_module_b.s`
Purpose: helper PPC64 ELF object defining `foo` with explicit global entry point `foo_gep` and local entry point `foo_lep`, plus a TOC entry `.LC0` to a constant float. Integration role: used by PPC64 relocation tests to ensure callers with different TOCs target the global entry point and recover callee TOC properly. Risk: helper only, but its exposed labels are essential to stub checks.
