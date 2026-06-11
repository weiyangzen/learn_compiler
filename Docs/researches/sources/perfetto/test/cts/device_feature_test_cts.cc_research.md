# Research: sources/perfetto/test/cts/device_feature_test_cts.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/device_feature_test_cts.cc`
Purpose: CTS guardrail for an infrastructure assumption in `atrace.rc`. Important symbol: single test asserting `_SC_NPROCESSORS_CONF <= 24`. Dependencies: libc `sysconf`. Integration role: catches device feature drift that would break buffer-clearing logic outside this test tree. Risk/study note: this is policy/compatibility validation, not tracing functionality.
