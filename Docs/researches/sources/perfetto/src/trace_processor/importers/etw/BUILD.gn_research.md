# Research: sources/perfetto/src/trace_processor/importers/etw/BUILD.gn

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/BUILD.gn`
Purpose: build split for ETW importer. `minimal` contains tracker/module scaffolding; `full` adds tokenizer/parser/module implementation and depends on sorter, syscall/i2c importers, and proto packet-sequence state generation.
Integration: separates a lighter ETW surface from the full parser pipeline. Study note: protobuf zero-copy targets under `protos/perfetto/trace/etw` are a key schema dependency.
