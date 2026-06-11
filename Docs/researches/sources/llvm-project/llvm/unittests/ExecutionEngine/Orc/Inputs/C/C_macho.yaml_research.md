# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/C/C_macho.yaml

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/C/C_macho.yaml`
- Purpose: fat Mach-O dylib fixture analogous to `C_linux.yaml`, exporting `sayC` and importing from three sibling dylibs.
- Important contents: slices for x86_64, arm64, and arm64e; `LC_LOAD_DYLIB` entries for `@rpath/libA.dylib`, `@rpath/libB.dylib`, and `@rpath/libZ.dylib`; three `LC_RPATH` entries point to `@loader_path/../A`, `../B`, and `../Z`. Export trie exposes `_sayC`; symbol/string tables list `_sayA`, `_sayB`, `_sayZ` as undefined imports.
- Dependencies: multi-dylib Mach-O loader metadata, per-slice stub/auth-stub layouts with three imported functions, chained fixups, and code signatures on arm64-family slices.
- Integration role: deterministic multi-dependency Mach-O fixture for loader/linker tests involving rpaths, imported-symbol stubs, and slice-aware dylib handling.
- Risks / study notes: this fixture encodes platform-specific import mechanics very explicitly: indirect symbol tables map three imports, and arm64e uses authenticated GOT/stub forms. As with `C_linux.yaml`, the declared `libZ` dependency is visible but not provided in this subset, so analysis must stop at the manifest boundary.
