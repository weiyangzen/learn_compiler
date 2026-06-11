# Research: sources/perfetto/include/perfetto/ext/base/android_utils.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/android_utils.h`
- Declares Android system-property access (`GetAndroidProp`) and cross-platform system metadata structs/functions (`Utsname`, `SystemInfo`, `GetUtsname`, `GetSystemInfo`, `GetPerfettoMachineName`).
- Integration is device/environment introspection. Risks: many fields are optional, Android-only property lookup is guarded out elsewhere, and implementations are not visible here.
