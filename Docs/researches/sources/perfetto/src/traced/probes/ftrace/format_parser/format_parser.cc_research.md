# Research: sources/perfetto/src/traced/probes/ftrace/format_parser/format_parser.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/format_parser/format_parser.cc`
Implements parsing of tracefs event `format` files into `FtraceEvent` and `FtraceEvent::Field`. Key helpers are `GetNameFromTypeAndName(...)`, `IsCommonFieldName(...)`, and the internal `ParseFtraceEventBody(...)`, which uses a fixed `sscanf` pattern and stops at `print fmt:`. Dependencies include `base::StringSplitter` and Perfetto logging. Integration role: this is the front-end that converts human-readable tracefs format descriptions into structured field metadata later used by translation logic and generic-event creation. Risks: parsing is intentionally format-string-sensitive, buffer-limited (`MAX_FIELD_LENGTH`), and tolerant only to the exact tracefs layout it expects; malformed or kernel-variant text can fail early, and `ParseFtraceEvent(...)` ignores the boolean return from `ParseFtraceEventBody(...)` once `format:` is found.
