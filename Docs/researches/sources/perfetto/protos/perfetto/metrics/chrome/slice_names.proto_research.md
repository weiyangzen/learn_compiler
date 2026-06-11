# Research: sources/perfetto/protos/perfetto/metrics/chrome/slice_names.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/slice_names.proto`
Purpose: exports slice names found in a trace for deobfuscation/translation uses. Key symbols: `ChromeSliceNames` with repeated `chrome_version_code` and repeated `slice_name`. Dependencies/integration: Chrome extension `chrome_slice_names`. Risks/study notes: parallel repeated fields are weaker than a structured pair message and may rely on positional conventions not encoded in the schema.
