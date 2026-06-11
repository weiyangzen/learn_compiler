# Research: sources/perfetto/src/traced/probes/ftrace/atrace_hal_wrapper.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/atrace_hal_wrapper.h`
Declares the HAL wrapper interface with virtual methods for listing and toggling vendor tracing categories. Important design point is destructor-triggered cleanup via the implementation’s private dynamic loader. Integration role is likely an optional atrace backend selected by higher-level ftrace control code.
