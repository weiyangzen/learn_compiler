# Research: sources/lttng-tools/src/common/filter-grammar-test.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/filter-grammar-test.cpp`
Standalone test/debug executable for the filter parser, IR generator, and bytecode generator. Important flow: parse stdin into a `filter_parser_ctx`, optionally print XML, generate IR, validate IR nesting, generate bytecode, and optionally dump raw bytecode plus relocation-table symbols. Dependencies are the filter parser/AST/bytecode components and some global logging-option symbols that satisfy common error/log code. Integration role: this is a developer-facing harness for validating grammar/compiler behavior outside the main daemon/client flow. Study note: it is intentionally procedural and exits on failure; the dumped relocation-table format aligns with the bytecode symbol iterator logic in `filter.cpp`.
