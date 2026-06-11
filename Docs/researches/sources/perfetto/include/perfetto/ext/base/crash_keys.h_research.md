# Research: sources/perfetto/include/perfetto/ext/base/crash_keys.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/crash_keys.h`
- Declares `CrashKey`, a globally-registered crash-report metadata primitive supporting int/string values and RAII clearing via `ScopedClear`. Storage uses relaxed atomics to stay async-crash friendly.
- Integration is directly tied to logging/crash reporting. Risks: intentionally weak consistency across threads, fixed max string size (`32`), and correct use requires long-lived static instances.
