# Research: sources/lttng-tools/src/common/filter/filter-visitor-ir-check-binary-op-nesting.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-check-binary-op-nesting.cpp`
- Purpose: nominally checks binary-op nesting depth in IR.
- Important symbols/config: `check_bin_op_nesting_recursive` traverses binary nodes with an incremented `nesting` parameter; public entrypoint is `filter_visitor_ir_check_binary_op_nesting`.
- Dependencies/integration/risks: intended to support backend register constraints mentioned elsewhere, but in this visible implementation `nesting` is never tested, so the pass currently only validates op tags and recursion structure. That looks like an incomplete or stubbed check.
