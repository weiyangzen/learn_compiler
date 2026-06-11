# Research: sources/lttng-tools/src/common/filter/filter-visitor-ir-check-binary-comparator.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-check-binary-comparator.cpp`
- Purpose: validates comparator legality over IR, mainly for string operands.
- Important symbols/config: `check_bin_comparator` recursively walks IR and only permits `==` / `!=` when either side is `IR_DATA_STRING`.
- Dependencies/integration/risks: runs after IR generation through `filter_visitor_ir_check_binary_comparator`. This is a semantic gate before bytecode generation. Risk is limited scope: it does not inspect non-string comparator semantics beyond what IR generation already screened.
