# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_controller_unittest.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_controller_unittest.cc`
Tests controller behavior with mocked tracefs and task runner infrastructure. Coverage includes non-existent event tolerance, bad-name rejection, single/multiple data source activation/teardown, controller-dies-first lifetime safety, buffer-size and drain-period policy, metadata helpers, kprobe stats parsing, secondary-instance lifecycle, instance path computation, and kernel-version polling support gating. Dependencies are fake tables/muxers plus mocked `Tracefs`, `AtraceWrapper`, and `TaskRunner`. Integration role: this file verifies controller-to-muxer/tracefs interactions and documents expected scheduling behavior such as when `PostDelayedTask` should occur. Risk note: these tests focus on control-plane effects, not actual raw-buffer parsing throughput or correctness.
