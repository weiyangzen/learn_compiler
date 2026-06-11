# Research: sources/lttng-ust/tests/regression/abi0-conflict/fake-ust.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/fake-ust.h`
Purpose: minimal header describing the fake ABI0 probe descriptor and detection symbol. Important symbols: `struct lttng_probe_desc`, `ltt_probe_register`, `init_usterr`. Integration role: shared contract between fake ABI0 library and dependent tests; study note: only includes the padding needed for the regression, not a full ABI model.
