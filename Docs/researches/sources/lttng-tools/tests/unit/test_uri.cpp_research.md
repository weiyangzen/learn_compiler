# Research: sources/lttng-tools/tests/unit/test_uri.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_uri.cpp`
- Purpose: validates URI parsing and comparison for network/file transport endpoints.
- Important symbols: `uri_parse()`, `uri_compare()`, `uri_free()`, `lttng_uri` fields (`dtype`, `utype`, `port`, `subdir`, destination unions).
- Dependencies: `common/uri.hpp`, TAP.
- Integration role: protects how CLI/session configuration strings map to internal URI arrays, including dual-control/data URIs for `net://`.
- Risks/study notes: expected values are asserted field-by-field, which is strong, but parsing coverage is fixed to a small catalog of IPv4/IPv6/file cases and a couple malformed inputs.
