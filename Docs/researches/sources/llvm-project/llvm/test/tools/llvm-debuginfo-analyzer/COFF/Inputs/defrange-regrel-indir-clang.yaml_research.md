# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/COFF/Inputs/defrange-regrel-indir-clang.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/COFF/Inputs/defrange-regrel-indir-clang.yaml`
- Purpose/role: Hand-authored COFF object fixture for debug-info analyzer coverage of `S_DEFRANGE_REGISTER_REL_INDIR` and related CodeView records.
- Key content: Defines `.text`, `.debug$S`, `.debug$T`; locals `f`, `a`, `b`, `c`; frame-pointer-relative and register-relative indirect defrange symbols with `OffsetInUdt` mapping into `Foo` fields. Includes line info, file checksums, type records, and relocation against `main`.
- Risks/study notes: High-value ABI/debug-data specimen. Good for studying CodeView subsection structure, COFF YAML schema, and how member offsets are modeled in local variable location records.
