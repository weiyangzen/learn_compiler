# Research: sources/perfetto/include/perfetto/base/compiler.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/compiler.h`
- Compiler abstraction header defining assumptions and attributes such as `PERFETTO_ASSUME`, `PERFETTO_WARN_UNUSED_RESULT`, sanitizers poison/unpoison helpers, `PERFETTO_EXPORT_ENTRYPOINT`, and endianness detection. It also provides `ignore_result`.
- Integration is low-level and ABI-adjacent because these macros shape visibility, UB suppression, sanitizer hooks, and debug identifiers. Risks: heavy compiler-specific branching and some helpers only exist on Clang/MSVC/GNU subsets.
