# Research: sources/lttng-ust/include/lttng/ust-error.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-error.h`
Purpose: public UST error codes plus stringification API. Important symbols are the `enum lttng_ust_error_code` values such as `LTTNG_UST_ERR_NOENT`, `...UNSUP_MAJOR`, `...PEERCRED_PID`, and `lttng_ust_strerror(int code)`, with a contract that APIs return negative enum values or `0`. Integration role is shared error reporting across control APIs; risk is callers mishandling the negative-value convention.
