# Research: sources/lttng-tools/src/common/compiler.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compiler.hpp`
- Purpose: compiler-version compatibility macro for flexible array members in affected GCC releases.
- Important symbols: `LTTNG_FLEXIBLE_ARRAY_MEMBER_LENGTH`.
- Dependencies/integration: headers defining ABI structs can use this macro to choose `0` vs empty flexible array declarator.
- Risks/study notes: specifically documents GCC 6.1-7.4 bug turning flexible-array-containing types into non-POD; ABI/layout-sensitive workaround.
