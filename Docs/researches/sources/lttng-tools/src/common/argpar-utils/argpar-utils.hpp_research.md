# Research: sources/lttng-tools/src/common/argpar-utils/argpar-utils.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/argpar-utils/argpar-utils.hpp`
- Purpose: public interface for the argpar wrapper layer. Defines `parse_next_item_status` and exposes `parse_next_item()` with printf-format checking.
- Important symbols: `PARSE_NEXT_ITEM_STATUS_*`, `WHILE_PARSING_ARG_N_ARG_FMT`, `fmt::formatter<parse_next_item_status>`, `ATTR_FORMAT_PRINTF(7, 8)`.
- Dependencies/integration: bridges C argpar APIs into code that also uses `fmt` formatting and LTTng macros; formatter specialization makes status enums loggable/printable in C++ code.
- Risks/study notes: contract says `*item` is always destroyed/reset on entry and `error_out` must be freed by caller on error; header embeds policy documentation that callers must follow.
