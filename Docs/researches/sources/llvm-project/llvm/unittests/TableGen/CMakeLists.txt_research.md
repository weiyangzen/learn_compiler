# Research: sources/llvm-project/llvm/unittests/TableGen/CMakeLists.txt

Source group: `group-007263-7a76afcf60eb`
Grouped report: `Docs/researches/groups/group-007263-7a76afcf60eb_research.md`

## `sources/llvm-project/llvm/unittests/TableGen/CMakeLists.txt`
- Purpose and integration: build glue for TableGen unit tests, generating automata/table headers from `Automata.td` and wiring the `TableGenTests` target.
- Important symbols and configuration: sets `LLVM_LINK_COMPONENTS` to `TableGen` and `Support`, defines `LLVM_TARGET_DEFINITIONS Automata.td`, runs `tablegen(... -gen-searchable-tables)` and `tablegen(... -gen-automata)`, creates `AutomataTestTableGen`, and links `LLVMTableGenCommon` plus `LLVMTableGen`.
- Risks and study notes: generated headers are mandatory for `AutomataTest.cpp`; if TableGen backend names, link components, or target dependencies move, this file is the integration point that will fail first.
