# Research: sources/lttng-tools/src/common/uri.hpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/uri.hpp`
- Purpose: packed URI data model and API declarations for URI parsing/comparison/stringification.
- Important symbols: enums `lttng_dst_type`, `lttng_uri_type`, `lttng_stream_type`, `lttng_proto_type`; packed `struct lttng_uri`; functions `uri_compare`, `uri_free`, `uri_parse`, `uri_parse_str_urls`, `uri_to_str_url`.
- Dependencies: `lttng/lttng.h` for `LTTNG_PATH_MAX`, `<netinet/in.h>` for address string sizes.
- Integration role: protocol-facing structure shared across parsing code and downstream transport/session configuration logic.
- Risks: packed struct implies ABI sensitivity; union member validity depends entirely on `dtype`.
- Study notes: `utype` currently only exposes destination mode; hop support is commented as future work.
