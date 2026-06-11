# Research: sources/llvm-project/llvm/test/MC/CSKY/relocation-specifier.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/relocation-specifier.s`
Purpose: tests relocation-specifier syntax in both instructions and data (`@TLSGD32`, `@GOTTPOFF`, `@TPOFF`, `@GOT`, `@plt`). Dependencies are `llvm-readelf -rs`; integration is relocation-name parsing and symbol typing, with study note that TLS globals remain undefined and typed in the symbol table.
