# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/A/A_linux.yaml

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/A/A_linux.yaml`
- Purpose: YAML description of an ELF shared object for input-driven object-format/linking tests.
- Important contents: x86_64 `ET_DYN` image exporting `sayA`; `.rodata` contains `"Hello from A\0"`. Dynamic linkage shows one `puts` PLT entry, GNU hash/version tables, RELA relocations, init/fini arrays, GOT/PLT layout, and exported dynamic symbol `sayA`.
- Dependencies: libc (`puts`, `__cxa_finalize`, weak TM clone hooks), ELF program headers, relocation records, and symbol tables encoded for LLVM YAML object tooling.
- Integration role: serves as stable binary-tooling test data for ELF parsing/loading/linking paths in ORC/JITLink-related tests.
- Risks / study notes: the file captures concrete ABI details such as relocation kinds (`R_X86_64_RELATIVE`, `GLOB_DAT`, `JUMP_SLOT`) and loadable segment protections. Any test depending on addresses, section names, or symbol visibility is tied to this exact fixture layout.
