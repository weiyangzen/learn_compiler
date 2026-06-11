# Research: sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Profiler.xml

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Profiler.xml`
- Purpose: D-Bus ABI definition for pluggable profiler endpoints.
- Important symbols/configuration: read-only `Capabilities` property (`a{sv}`), `Start(options, fd)` with Unix FD passing, and `Stop()`.
- Dependencies/integration: code-generated into `IpcProfiler*` types and implemented here by the RAPL profiler.
- Risks/study notes: `Capabilities` is documented as implementation-specific; no concrete capability schema is defined in the XML itself.
