# Research: sources/perfetto/src/traced/probes/system_info/system_info_data_source.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/probes/system_info/system_info_data_source.h`
- Purpose: declares the probe data source wrapper for system info collection.
- Important symbols: `SystemInfoDataSource`, `descriptor`, overridable `ReadCpuInfo()` and `ReadFile()` for tests, members `writer_`, `cpu_freq_info_`, `include_irq_mapping_`.
- Dependencies: `ProbesDataSource`, `TraceWriter`, `CpuFreqInfo`, `base::CpuInfo`, `DataSourceConfig`.
- Integration role: narrow interface layer between traced probe lifecycle (`Start`, `Flush`) and OS readers.
- Risks: interface is intentionally minimal; file reading and CPU parsing are virtual only for testing, not abstraction/general extension.
