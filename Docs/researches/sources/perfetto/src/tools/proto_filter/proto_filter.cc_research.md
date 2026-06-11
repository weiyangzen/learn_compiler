# Research: sources/perfetto/src/tools/proto_filter/proto_filter.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/proto_filter/proto_filter.cc`
Purpose: multifunction host tool for loading proto schemas, generating filter bytecode, applying bytecode/config-driven filtering to binary protos, and printing field-usage or schema summaries. Important symbols are the CLI options (`--schema_in`, `--root_message`, `--msg_in/out`, `--config_in`, `--filter_in/out`, `--filter_oct_out`, `--overlay_v54_*`, `--min-bytecode-parser`, `--dedupe`), conversion helpers for string-filter policies/semantic types, and the main flow around `FilterUtil`, `MessageFilter`, and `TraceConfigTxtToPb`; integration role is Perfetto’s bytecode-based proto filtering/redaction toolchain; risks/study notes: behavior is mode-dependent and complex, base/v54 string-filter chains are merged by rule name/comments, and raw bytecode output without `--dedupe` is explicitly warned as potentially wasteful.
