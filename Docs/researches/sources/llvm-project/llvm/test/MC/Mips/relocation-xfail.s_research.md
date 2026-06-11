# Research: sources/llvm-project/llvm/test/MC/Mips/relocation-xfail.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/relocation-xfail.s`
Known-failing regression test for microMIPS addend semantics when a symbol like `baz` aliases microMIPS code and therefore needs the ISA-mode bit reflected in the addend (`0x9`, not `0x8`). It documents an unresolved integration issue between symbol-table equivalence and relocation addend encoding for `%got/%lo` and `.gpword`.
