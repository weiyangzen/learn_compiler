# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/C/C_linux.yaml

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/C/C_linux.yaml`
- Purpose: ELF shared-object fixture representing a consumer library that depends on multiple sibling dylibs and exports `sayC`.
- Important contents: `DT_NEEDED` entries reference `libA.so`, `libB.so`, and `libZ.so`; `DT_RUNPATH` is `$ORIGIN/../A:$ORIGIN/../B:$ORIGIN/../Z`. PLT relocations target `sayA`, `sayB`, and `sayZ`, while local export `sayC` lives in `.text`.
- Dependencies: three external function imports, ELF dynamic loader metadata, multiple `JUMP_SLOT` relocations, and standard init/fini/GOT/PLT state.
- Integration role: fixture for testing multi-dylib dependency resolution, runpath handling, and symbol binding across dependent shared objects.
- Risks / study notes: this is the most dependency-rich ELF input here. The unresolved reference to `sayZ` with a declared `libZ.so` dependency is deliberate test material; consumers must not assume all referenced binaries are present in the manifest subset.
