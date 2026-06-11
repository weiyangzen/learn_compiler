# Research: sources/llvm-project/llvm/test/TableGen/AnonDefinitionOnDemand.td

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/TableGen/AnonDefinitionOnDemand.td`
Purpose: regression test for synthesizing anonymous defs when a record-valued field is initialized with a class application like `foo<1>`. Important symbols are `anonymous_0`, `anonymous_1`, and defs `X`/`ZD` that trigger on-demand instantiation. Risk: record uniquing vs duplicate synthesis.
