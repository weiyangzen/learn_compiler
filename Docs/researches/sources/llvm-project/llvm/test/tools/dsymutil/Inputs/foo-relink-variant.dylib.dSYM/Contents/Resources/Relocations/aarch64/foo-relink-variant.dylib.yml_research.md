# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/foo-relink-variant.dylib.dSYM/Contents/Resources/Relocations/aarch64/foo-relink-variant.dylib.yml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/foo-relink-variant.dylib.dSYM/Contents/Resources/Relocations/aarch64/foo-relink-variant.dylib.yml`
Purpose: arm64 relocation fixture for a variant `foo` dylib dSYM bundle. Important schema: relocations reference `_foo` and `_altfoo` with variant-specific binary addresses and sizes. Integration: paired comparison input for dsymutil relink tests. Risks/study notes: absence of `_foo_unused` here is likely deliberate relative to the base file.
