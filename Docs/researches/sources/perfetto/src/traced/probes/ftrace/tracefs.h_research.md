# Research: sources/perfetto/src/traced/probes/ftrace/tracefs.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/tracefs.h`
Purpose: declares the tracefs abstraction and test seams. The API spans event control, kprobes, tracers, function filters, event triggers, clock/cpumask/buffer configuration, raw pipe access, and filesystem capability checks.

Important symbols/configuration: `kKretprobeDefaultMaxactives` is surfaced as a compile-time string constant; many methods are `virtual` specifically for testing/mocking. Integration role: this is the main boundary between Perfetto ftrace logic and the kernel tracefs filesystem. Study note: protected virtual I/O methods make the class easy to mock but also expose many tiny behavior points to tests.
