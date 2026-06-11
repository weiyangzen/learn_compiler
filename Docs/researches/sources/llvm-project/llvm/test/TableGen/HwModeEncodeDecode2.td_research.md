# Research: sources/llvm-project/llvm/test/TableGen/HwModeEncodeDecode2.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/HwModeEncodeDecode2.td`
Purpose: tests decoder-table duplicate suppression for per-hwmode decoding with `--suppress-per-hwmode-duplicates=O2`. Important symbols are the same `foo`/`bar`/`baz` pattern plus `unrelated` in alternate decoder namespace; dependencies are disassembler generation and suppression flag behavior. Integration role: verifies mode-invariant instructions are duplicated by default but collapsed into shared default tables under suppression, including separate handling by decoder namespace. Risk/study note: the optimization changes table topology, so downstream code that assumes per-mode duplication would be fragile.
