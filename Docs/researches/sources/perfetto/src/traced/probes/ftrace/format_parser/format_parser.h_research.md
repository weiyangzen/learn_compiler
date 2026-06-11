# Research: sources/perfetto/src/traced/probes/ftrace/format_parser/format_parser.h

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/format_parser/format_parser.h`
Declares the `FtraceEvent` parsed representation and the parser entry points. `FtraceEvent::Field` stores raw textual `type_and_name`, numeric layout (`offset`, `size`), and signedness, with equality defined via `std::tie` for testability. The header comment explicitly warns that `proto_translation_table.cc` has fallback logic for `page_header` and `print`, so structural changes here have compatibility impact outside this subset. Integration-wise, `ParseFtraceEventBody(...)` and `ParseFtraceEvent(...)` provide the reusable API for consuming tracefs format files. Study note: this type is intentionally lower-level than `Event`/`Field` in `event_info_constants.h`; it describes discovered kernel ABI, not protobuf mapping.
