# Research: sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser.cc

Source group: `group-007548-4cf3b734029e`
Grouped report: `Docs/researches/groups/group-007548-4cf3b734029e_research.md`

## `sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser.cc`
Purpose: parse per-CPU ftrace stats text from `tracefs` into structured `FtraceCpuStats`/`FtraceStats`.

Important symbols/configuration:
- `ExtractInt`, `ExtractDouble`: minimal helpers that scan for `:` and parse the suffix with `atoi` / `strtod`.
- `DumpCpuStats(std::string, FtraceCpuStats*)`: line-based parser for keys `entries`, `overrun`, `commit overrun`, `bytes`, `oldest event ts`, `now ts`, `dropped events`, and `read events`.
- `DumpAllCpuStats(Tracefs*, FtraceStats*)`: enumerates `Tracefs::NumberOfCpus()`, reads each CPU’s stats text with `ReadCpuStats`, and fills `stats->cpu_stats`.

Dependencies:
- `base::StringSplitter` and `base::StartsWith` for simple text parsing.
- `Tracefs` as the source of per-CPU stats text.
- `FtraceStats` / `FtraceCpuStats` as output structs.

Integration role:
- Bridges textual kernel tracefs stats into Perfetto’s structured stats collection path, likely for diagnostics/health reporting around ftrace buffers.

Risks:
- Parsing is intentionally loose and silent: unknown/malformed lines are ignored, missing `:` returns zero, and `atoi`/`strtod` provide no error reporting.
- Prefix matching order matters; current order correctly checks `"commit overrun"` after `"overrun"` because the latter does not prefix the former, but future keys could collide.
- `DumpAllCpuStats` aborts on the first CPU read failure, so partial stats are not preserved as a success case.

Study notes:
- The parser expects the exact tracefs textual format but tolerates arbitrary spacing after `:`.
- This code is small but operationally important because all counters default to zero on parse failure of individual lines.
