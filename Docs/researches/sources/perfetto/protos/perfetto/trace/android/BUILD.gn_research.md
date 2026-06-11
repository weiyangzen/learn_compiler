# Research: sources/perfetto/protos/perfetto/trace/android/BUILD.gn

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/BUILD.gn`
Purpose: Android-specific trace proto build organization, including Winscope. Important config: base Android target, `winscope_common`, `winscope_regular`, `winscope_extensions` (zero-only generation, custom `import_dirs`), `perfetto_winscope_extensions_zero`, and descriptor-generating `winscope_@TYPE@`. Dependencies: `../../common`, many Android proto files, and descriptor consumer in trace processor. Integration role: separates direct `TracePacket` Android protos from Winscope extension protos and descriptor generation. Risks/study: `winscope_extensions_@TYPE@` only generates `zero`, so readers needing `lite/cpp` should not assume all generator variants exist.
