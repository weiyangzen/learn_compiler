# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/foo-relink.dylib.dSYM/Contents/Resources/Relocations/aarch64/foo-relink.dylib.yml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/foo-relink.dylib.dSYM/Contents/Resources/Relocations/aarch64/foo-relink.dylib.yml`
Purpose: base arm64 relocation fixture for `foo-relink.dylib`. Important schema: relocations include `_foo`, `_foo_unused`, and `_altfoo`, each with fixed address/size metadata. Integration: reference case for relink/regression tests. Risks/study notes: contrasts with the variant file to test symbol addition/removal and address movement.
