# Research: sources/perfetto/src/traced/probes/ftrace/format_parser/BUILD.gn

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/format_parser/BUILD.gn`
Build definition for the ftrace format parser library and its unit tests. `source_set("format_parser")` builds `format_parser.cc/.h` with base dependencies; `perfetto_unittest_source_set("unittests")` links the parser plus gtest/gmock. Integration-wise, this isolates parsing of tracefs `format` files from higher-level translation-table/controller code. The GN file is simple but relevant for study because it shows this parser is intended as a reusable leaf component. Risk is low here; the main practical note is that tests are built as a separate source set, so parser behavior is meant to be independently validated.
