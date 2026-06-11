# Research: sources/perfetto/src/trace_processor/importers/systrace/BUILD.gn

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/BUILD.gn`
Purpose: GN targets for systrace import. It splits lightweight line structure, parser, full tokenizer/trace parser, and unit tests.

Important configuration: `full` depends on regex support, sorter, common importer infrastructure, ftrace importer, and minimal storage; `unittests` target only lists `systrace_parser_unittest.cc`. Study note: the split target layout mirrors the pipeline stages: raw line, parsed line, then higher-level trace parsing.
