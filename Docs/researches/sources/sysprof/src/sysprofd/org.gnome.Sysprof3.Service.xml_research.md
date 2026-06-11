# Research: sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Service.xml

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Service.xml`
- Purpose: D-Bus ABI for the main privileged Sysprof service.
- Important symbols/configuration: methods for `PerfEventOpen`, `GetProcFile`, `GetProcFd`, `ListProcesses`, `GetProcessInfo`, `SetGovernor`, and `SetParanoid`; several methods use Unix FD passing.
- Dependencies/integration: directly drives the generated `IpcService` skeleton/proxy code used by `ipc-service-impl.c`.
- Risks/study notes: `GetProcFile`/`GetProcFd` paths are typed as `ay` even though the implementation treats them like C strings, so callers must respect NUL-terminated string expectations despite the byte-array ABI.
