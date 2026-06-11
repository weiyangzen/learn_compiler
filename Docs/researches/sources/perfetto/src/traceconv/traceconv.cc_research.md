# Research: sources/perfetto/src/traceconv/traceconv.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/traceconv.cc`
- Purpose: CLI frontend for all trace conversion modes, argument parsing, stdin/stdout/file handling, and dispatch to conversion helpers.
- Important symbols/config: `Usage`, `StringToUint64OrDie`, `TextToTrace`, `Main`; supports `systrace`, `json`, `ctrace`, `text`, `profile`, `symbolize`, `deobfuscate`, `firefox`, `decompress_packets`, `bundle`, and `binary`. `bundle` builds `BundleContext` from flags plus env (`ANDROID_PRODUCT_OUT`, `HOME`, `root_dir="/"`).
- Risk/study notes: parser is hand-written and validation-heavy; mode-specific option gating is here, so new modes/flags must be reflected in usage text and guard clauses together.
