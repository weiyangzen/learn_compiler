# Research: sources/lttng-tools/src/common/filter/filter-visitor-ir-validate-string.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-visitor-ir-validate-string.cpp`
- Purpose: validates escape usage inside string literals in IR.
- Important symbols/config: `parse_char` only accepts escaped `\\` and `\*`; bare `*` is treated as wildcard, all other escapes are rejected. `validate_string` walks the IR and checks `IR_DATA_STRING` payloads.
- Dependencies/integration/risks: this is a strict parser-side semantic pass for literal syntax. Study note: wildcard recognition happens here, but normalization/typing happened earlier; invalid escapes fail the pipeline even if later passes could otherwise ignore them.
