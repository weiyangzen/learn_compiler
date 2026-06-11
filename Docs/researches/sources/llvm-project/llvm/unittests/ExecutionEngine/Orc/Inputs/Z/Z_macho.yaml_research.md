# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/Z/Z_macho.yaml

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/Z/Z_macho.yaml`
- Purpose: fat Mach-O fixture for `libZ.dylib`, again used by library-resolution tests, with three slices: x86_64, arm64, and arm64e.
- Important contents: each slice exports `_sayZ`, imports `_printf`, embeds `@rpath/libZ.dylib` as `LC_ID_DYLIB`, includes chained fixups and export trie data, and stores `"Hello from Z\n\0"` in `__cstring`.
- Dependencies/config: fat header plus per-slice `LC_SEGMENT_64`, `LC_DYLD_CHAINED_FIXUPS`, `LC_DYLD_EXPORTS_TRIE`, `LC_SYMTAB`, `LC_DYSYMTAB`, `LC_LOAD_DYLIB /usr/lib/libSystem.B.dylib`; arm64e uses `__auth_stubs` and `__auth_got`.
- Integration role: lets `LibraryResolverTest.cpp` validate Mach-O symbol enumeration and rpath/loader-path substitution across Apple architectures without needing checked-in binaries.
- Risks: these fixtures encode modern dyld features; consumers that assume older relocation models may fail. The exact slice choice depends on host triple logic in tests.
- Study notes: the fixture is intentionally richer than a minimal dylib because resolver code needs realistic export/import and path metadata, not just a symbol table.
