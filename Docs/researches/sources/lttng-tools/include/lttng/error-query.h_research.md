# Research: sources/lttng-tools/include/lttng/error-query.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/error-query.h`
Purpose: public API for constructing and executing diagnostic error queries against endpoints. Important symbols: opaque query/result/result-set types; status enums; constructors for trigger/condition/action queries; execution and result-accessor APIs. Dependencies: exported core `lttng.h`, trigger API, endpoint API indirectly via function signatures. Integration role: user-visible diagnostics surface, currently documented as supporting the sessiond command endpoint. Risks/study notes: result types are intentionally extensible (`COUNTER` plus `UNKNOWN`), so callers should branch on result type rather than assuming counters only; there is a duplicated `LTTNG_EXPORT` token on one declaration, suggesting header hygiene debt but not semantic change.
