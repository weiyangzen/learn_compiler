# Research: sources/lttng-tools/src/common/uri.cpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/uri.cpp`
- Purpose: parse, normalize, compare, and stringify LTTng destination URIs for file and TCP/net transports.
- Important symbols: protocol table `proto_uri[]`; `get_uri_proto()`; `set_ip_address()` with numeric parse, `getaddrinfo()`, and localhost fallback; `set_default_uri_attr()`; `uri_parse()`; `uri_parse_str_urls()`; `uri_compare()`; `uri_to_str_url()`.
- Dependencies: defaults for control/data ports, `c_string_view`, address conversion/resolution APIs, path/socket constants, utility `utils_strdupdelim`.
- Integration role: canonical front door for turning CLI/config destination strings into `lttng_uri` arrays, including the special `net://` dual-URI control/data form.
- Risks: parser is hand-written and separator-sensitive; `atoi()` is used for ports without overflow diagnostics beyond range check; host resolution behavior depends on system resolver except for explicit localhost fallback; `uri_parse_str_urls()` increments `idx` by one after copying `ctrl_uri_count` elements, so when `ctrl_uri_count == 2` the subsequent data URI copy target would be wrong if that path were reachable.
- Study notes: equality avoids `memcmp()` specifically to dodge union padding issues; full filesystem paths are auto-promoted to `file://` only in `uri_parse_str_urls()`, not in bare `uri_parse()`.
