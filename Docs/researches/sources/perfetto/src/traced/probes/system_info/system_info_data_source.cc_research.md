# Research: sources/perfetto/src/traced/probes/system_info/system_info_data_source.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/probes/system_info/system_info_data_source.cc`
- Purpose: emits a one-shot `linux.system_info` trace payload at `Start()`, primarily CPU metadata and, when enabled, IRQ ID-to-name mappings parsed from `/proc/interrupts`.
- Important symbols: `InterruptMapping`; `ReadInterruptMappings()`; static `descriptor`; `SystemInfoDataSource::Start()`, `Flush()`, `ReadCpuInfo()`, `ReadFile()`. Config flag `include_irq_mapping_` comes from `config.system_info_config().irq_names()`.
- Dependencies: `base::ReadCpuInfo`, `CpuFreqInfo`, sysfs `/sys/devices/system/cpu/cpu*/cpu_capacity`, `/proc/interrupts`, and pbzero trace protos (`cpu_info`, `interrupt_info`, `trace_packet`).
- Integration role: bridges OS-exposed CPU/IRQ state into Perfetto packets via `TraceWriter`; CPU info is always attempted, IRQ mapping is optional and written as a second packet.
- Risks: parser is heuristic and Linux-format-sensitive; unknown interrupt row shapes are skipped or fall back to last token; `packet->Finalize()` is explicit for CPU packet but not for the IRQ packet, relying on handle/destructor semantics not shown here; repeated `ReadFile` per CPU may be relatively expensive.
- Study notes: ARM ID fields are only emitted when all five ARM-specific optionals are present; partial ARM metadata only logs a debug message. Feature bits are emitted only when nonzero.
