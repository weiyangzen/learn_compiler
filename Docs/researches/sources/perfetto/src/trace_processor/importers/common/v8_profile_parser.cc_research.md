# Research: sources/perfetto/src/trace_processor/importers/common/v8_profile_parser.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/v8_profile_parser.cc`
Purpose: JSON parser for V8 CPU profile payloads using `json::SimpleJsonParser`. Main flow is `ParseV8Profile`/`ParseV8ProfileArgs`, decomposed into `ParseProfileFields`, `ParseCpuProfile`, `ParseNodes`, `ParseNode`, and `ParseCallFrame`.
Integration: converts trace-embedded JSON blobs into typed `V8Profile` structs for later ingestion. Risks/study notes: parser is intentionally partial and skips unknown fields, but it also tolerates missing required fields silently by leaving defaults/optionals unset.
