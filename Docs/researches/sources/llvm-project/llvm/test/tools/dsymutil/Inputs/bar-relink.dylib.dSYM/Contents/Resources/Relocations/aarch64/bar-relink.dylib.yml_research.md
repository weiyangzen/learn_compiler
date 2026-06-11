# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/bar-relink.dylib.dSYM/Contents/Resources/Relocations/aarch64/bar-relink.dylib.yml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/bar-relink.dylib.dSYM/Contents/Resources/Relocations/aarch64/bar-relink.dylib.yml`
Purpose: base relocation-map fixture for `bar-relink.dylib` on arm64. Important schema: same relocation fields as the variant file, but symbol addresses differ. Integration: paired with the variant to test relink behavior against changed binary layouts. Risks/study notes: small address deltas are likely the exact regression surface.
