# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/symbolformat.cpp

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/symbolformat.cpp`
- Purpose: rich C++ source designed to emit diverse PDB symbol/type records.
- Important symbols/config: abstract/virtual `A`, virtual inheritance via `B`, nested enum/typedef members in `MemberTest`, many scalar/pointer/array globals, pointer-to-member references in `main`, and `_purecall` stub to satisfy linkage.
- Dependencies/integration: compile and link instructions in comments define the artifact shape; paired with `symbolformat-fpo.cpp`.
- Risks/study notes: the file is about forcing debug-info coverage, not runtime behavior; locals in `main` intentionally reference enums, typedefs, member functions, globals, and inheritance metadata so the linker cannot discard related symbols.
