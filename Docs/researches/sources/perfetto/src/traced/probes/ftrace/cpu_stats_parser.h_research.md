# Research: sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser.h

Source group: `group-007548-4cf3b734029e`
Grouped report: `Docs/researches/groups/group-007548-4cf3b734029e_research.md`

## `sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser.h`
Purpose: public declaration surface for CPU stats parsing helpers.

Important symbols/configuration:
- Forward declarations for `Tracefs`, `FtraceStats`, `FtraceCpuStats`.
- APIs:
  - `bool DumpCpuStats(std::string text, FtraceCpuStats*)`
  - `bool DumpAllCpuStats(Tracefs*, FtraceStats*)`

Dependencies:
- Only `<string>` in the header; concrete struct/class definitions are intentionally deferred to implementation users.

Integration role:
- Keeps the parser interface lightweight and avoids pulling ftrace implementation details into dependents.

Risks:
- Raw-pointer API implies caller-owned storage and no null-safety enforcement in the declaration.
- The names say “Dump” but behavior is parse/fill, so semantics are slightly non-obvious without implementation context.

Study notes:
- This header is intentionally thin; most of the real contract is embodied by the accepted tracefs keys in `cpu_stats_parser.cc` and by the unit test.
