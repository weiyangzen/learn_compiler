# Research: sources/perfetto/src/tracing/test/tracing_integration_test.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/tracing_integration_test.cc`
End-to-end IPC tracing tests covering producer/consumer/service interaction, buffer readback, trace stats, file output, disconnect errors, and SMB scraping on flush. It wires `ServiceIPCHost`, IPC clients, sockets, trace writers, and generated protos together; key risks are async expectation timing, OS-specific clock packet assumptions, and duplicated local mock types instead of the reusable harnesses.
