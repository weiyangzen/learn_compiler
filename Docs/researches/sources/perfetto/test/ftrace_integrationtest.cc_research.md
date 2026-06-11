# Research: sources/perfetto/test/ftrace_integrationtest.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/ftrace_integrationtest.cc`
Purpose: integration tests for the `linux.ftrace` producer and related kernel-symbol/stat behavior. Important symbols: `PerfettoFtraceIntegrationTest` setup that mounts/controls `Tracefs`, tests for basic producer output, flush behavior via trace marker, kernel address symbolization, and reporting of unknown ftrace/atrace failures in `FtraceStats`. Dependencies: `Tracefs`, `FtraceController`/probes, `TestHelper`, ftrace-related protos, and optional Android app utilities. Integration role: exercises actual kernel tracing paths rather than fake producer paths. Risks/study notes: highly environment-dependent; Linux may require tracefs permissions or root, and several tests are build/arch-gated due to flakiness or kernel constraints.
