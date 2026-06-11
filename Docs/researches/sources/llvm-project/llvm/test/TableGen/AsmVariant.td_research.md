# Research: sources/llvm-project/llvm/test/TableGen/AsmVariant.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/AsmVariant.td`
Purpose: tests assembly parser variant routing via `AsmVariantName`. Key configuration is target-level `AssemblyParserVariants = [Foo..., Bar...]`, instruction `foo` with `AsmVariantName = "Foo"`, and alias `BarAlias` with `"Bar"`. Role: ensures matcher tables are split per variant and aliases land in the correct table. Risk/study note: variant-name string matching is the fragile part.
