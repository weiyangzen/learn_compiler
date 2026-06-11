# Research: sources/perfetto/src/trace_processor/util/json_parser.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/json_parser.h`
Purpose: implements a standalone JSON tokenizer/parser plus incremental iterator, all header-only. Important pieces are `JsonValue`, `Null/Object/Array`, internal scanners/parsers (`SkipWhitespace`, `UnescapeString`, `ScanString`, `ParseString`, `ScanToEndOfDelimitedBlock`, `StringToInt64`, `StringToDouble`, `ParseNumber`), public `ParseValue`, and `Iterator` with `ParseStart`, `ParseObjectFieldWithoutRecursing`, `ParseAndRecurse`, and `CollectCurrentScope`. Integration role: low-allocation parsing for trace processor utilities that need either leaf parsing or streaming traversal. Risks/study notes: parser is intentionally lenient in some escape handling, numbers require a delimiter after the token because end-of-buffer is treated as incomplete, and unicode surrogate pairs are rejected on parse even though serializer can emit them.
