# Research: sources/perfetto/src/traced/probes/system_info/system_info_data_source_unittest.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/probes/system_info/system_info_data_source_unittest.cc`
- Purpose: validates CPU packet serialization and `/proc/interrupts` parsing across ARM- and x86-style layouts.
- Important symbols/config: `TestSystemInfoDataSource` mocks `ReadCpuInfo`/`ReadFile`; fixtures use `TraceWriterForTesting` and `CpuFreqInfoForTesting`; `MakeIrqNamesConfig()` enables IRQ output.
- Dependencies: generated `gen` protos for decoding packets, gMock expectations, CPU feature allowlist constants.
- Integration role: documents expected protobuf shape and parser behavior, including trigger-token anchoring, fallback naming, skipped pseudo IRQs, capacity/frequency/ARM ID population.
- Risks highlighted by tests: parser intentionally ignores malformed or nonnumeric lines; CPU feature bits are allowlist-driven and only specific mock features (`mte`, `mte3`) are asserted.
- Study notes: tests imply `Start()` writes multiple packets when IRQ names are enabled and that consumers must search packet stream rather than assume packet order by type.
