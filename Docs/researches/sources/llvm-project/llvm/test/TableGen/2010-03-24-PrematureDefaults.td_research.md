# Research: sources/llvm-project/llvm/test/TableGen/2010-03-24-PrematureDefaults.td

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/TableGen/2010-03-24-PrematureDefaults.td`
Purpose: regression for premature default-template resolution when one field references another templated record. Important symbols are classes `A`, `B`, `C`, defaults `a1/a2`, and `Bits = X.Bits` / `Bits = x.Bits`. Study note: this captures a subtle evaluation-order bug in TableGen template instantiation.
