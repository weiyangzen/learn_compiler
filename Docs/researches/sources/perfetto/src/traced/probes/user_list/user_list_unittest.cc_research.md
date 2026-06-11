# Research: sources/perfetto/src/traced/probes/user_list/user_list_unittest.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/probes/user_list/user_list_unittest.cc`
- Purpose: exercises individual line parsing and whole-stream parsing, especially filtering/redaction behavior.
- Important symbols: `CreateStreamFromString()` pipe helper; tests for valid lines, incomplete lines, invalid UIDs, unfiltered streams, partial/all/no filter matches.
- Dependencies: `base::Pipe`, `ScopedFstream`, `protozero::HeapBuffered`, generated decode proto `AndroidUserList`.
- Integration role: specifies on-wire behavior: parsing preserves all rows, only `type` is redacted when filter misses.
- Risks surfaced: malformed input aborts parsing on first bad line rather than partially emitting later lines; tests do not cover `Start()` file-open error path.
