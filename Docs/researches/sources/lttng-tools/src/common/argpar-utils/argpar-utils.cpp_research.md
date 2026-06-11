# Research: sources/lttng-tools/src/common/argpar-utils/argpar-utils.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/argpar-utils/argpar-utils.cpp`
- Purpose: wraps `argpar_iter_next()` with LTTng-specific status mapping and consistent error logging. `format_arg_error_v()` turns `argpar_error` variants into human-readable messages, optionally prefixed by formatted context text.
- Important symbols: `parse_next_item()`, `format_arg_error_v()`, `WHILE_PARSING_ARG_N_ARG_FMT`, `ARGPAR_ITEM_DESTROY_AND_RESET`, `ARGPAR_ITER_NEXT_STATUS_*`, `ARGPAR_ERROR_TYPE_*`.
- Dependencies/integration: depends on vendor `argpar`, `common/error.hpp` logging, and string append helpers from `common/string-utils`. Used by higher-level CLI parsers that need “unknown option ends parsing” behavior.
- Risks/study notes: unknown-option handling is policy-driven via `unknown_opt_is_error`; `error_out` ownership is carefully transferred/destroyed; default switch branches `abort()`, so new upstream enum values require updates here.
