# Research: sources/llvm-project/llvm/test/SymbolRewriter/rewrite.map

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/SymbolRewriter/rewrite.map`
Purpose: declarative mapping file for SymbolRewriter tests, covering exact matches, regex transforms, naked functions, imported/exported rewrites, aliases, COMDAT cases, and intentionally bad regex sources. Important symbols are rule kinds (`function`, `global variable`, `global alias`) plus `source`, `target`, `transform`, and `naked`. Study note: this file is about rule-language surface area more than code generation.
