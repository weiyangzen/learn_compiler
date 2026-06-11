# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/Z/Z_linux.yaml

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/Z/Z_linux.yaml`
- Purpose: YAML fixture for `yaml2obj` that materializes a small x86_64 ELF shared object `libZ.so` used by ORC library-resolution tests.
- Important contents: exports `sayZ` at `0x1119`, imports `puts@GLIBC_2.2.5`, declares `DT_NEEDED libc.so.6`, has `.init_array/.fini_array`, GNU hash/version sections, RELA relocations, GOT/PLT, and the string `"Hello from Z\0"` in `.rodata`.
- Dependencies/config: Linux ELF64, `ET_DYN`, `EM_X86_64`, version need on `GLIBC_2.2.5`; relocation mix includes `R_X86_64_RELATIVE`, `GLOB_DAT`, and `JUMP_SLOT`.
- Integration role: feeds `LibraryResolverTest.cpp`, where test setup converts this YAML to a real `.so` and exercises symbol enumeration and path resolution.
- Risks: test assumptions are ABI-sensitive; hard-coded offsets, version records, and dynamic tags can break if resolver/scanner logic starts depending on details not represented here. The build-id note is synthetic and not semantically important.
- Study notes: `sayZ` is the only exported function of interest; undefined dynamic symbols model realistic loader metadata while keeping the fixture minimal.
