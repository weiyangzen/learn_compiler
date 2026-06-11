# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/bar-relink-variant.dylib.dSYM/Contents/Resources/Relocations/aarch64/bar-relink-variant.dylib.yml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/bar-relink-variant.dylib.dSYM/Contents/Resources/Relocations/aarch64/bar-relink-variant.dylib.yml`
Purpose: relocation-map fixture for relinking a variant `bar` dylib dsym bundle on arm64. Important schema: `triple`, `binary-path`, and relocation entries with `offset`, `size`, `symName`, object/binary addresses, and symbol sizes. Integration: feeds dsymutil relink tests that compare relocation-driven symbol resolution across binary variants. Risks/study notes: symbol sizes/addresses are part of the golden ABI-like contract.
