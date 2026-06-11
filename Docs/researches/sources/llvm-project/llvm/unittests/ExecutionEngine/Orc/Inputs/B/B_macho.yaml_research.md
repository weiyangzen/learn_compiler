# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/B/B_macho.yaml

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/B/B_macho.yaml`
- Purpose: fat Mach-O dylib fixture parallel to A, exporting `sayB`.
- Important contents: x86_64, arm64, and arm64e slices; `LC_ID_DYLIB` is `@rpath/libB.dylib`; export trie publishes `_sayB`; imports `_printf`; string contents change to `"Hello from B\n\0"` in Mach-O slices.
- Dependencies: same Mach-O command families as A, including chained fixups and authenticated sections for arm64e.
- Integration role: second Mach-O fixture for multi-library tests needing separate dylib identities and exports with otherwise controlled structure.
- Risks / study notes: like A, slice-specific ABI details matter. The near-isomorphism with A suggests tests are meant to compare loader/linker behavior across multiple dylibs, not across differing binary complexity.
