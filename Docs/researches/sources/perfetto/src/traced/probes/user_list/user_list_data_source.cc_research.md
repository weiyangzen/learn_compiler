# Research: sources/perfetto/src/traced/probes/user_list/user_list_data_source.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/probes/user_list/user_list_data_source.cc`
- Purpose: reads `/data/system/users/user.list`, parses `type uid` lines, optionally redacts user types not present in a config allowlist, and emits an `AndroidUserList` trace packet.
- Important symbols: static `descriptor` named `android.user_list`; ctor decodes `user_list_config_raw()` into `user_type_filter_`; `Start()`, `Flush()`, `ReadUserListLine()`, `ParseUserListStream()`.
- Dependencies: `ScopedFstream`, `StringSplitter`, `CStringToInt32`, `TraceWriter`, pbzero `AndroidUserList`, filesystem path `/data/system/users/user.list`.
- Integration role: one-shot probe source for Android multi-user metadata, with error reporting via `user_list_packet->set_error(errno_or_parse_code)`.
- Risks: parser returns `-1` although comments mention `EPROTO`; line buffer is fixed at 2048 bytes; every parsed line adds a user entry even when filtered, so filtering is redaction not selection; `Flush()` is a no-op callback because data is flushed in `Start()`.
- Study notes: if `fopen` fails, the packet is still finalized and flushed with an error code. Filtered types are rewritten to literal `android.os.usertype.FILTERED`.
