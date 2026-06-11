# Research: sources/llvm-project/llvm/test/TableGen/duplicate-include.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/duplicate-include.td`
Include-processing regression test. It includes `duplicate-include.inc` twice and expects only one `InInclude` def because the `.inc` file uses preprocessor guards. This covers include/preprocessor interaction.
