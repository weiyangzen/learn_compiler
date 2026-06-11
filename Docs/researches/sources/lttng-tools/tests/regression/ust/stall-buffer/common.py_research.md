# Research: sources/lttng-tools/tests/regression/ust/stall-buffer/common.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/stall-buffer/common.py`
Purpose: shared support for stall-buffer tests: scenario description, GDB script generation, traced app lifecycle, trace statistics extraction with `bt2`, and trace dumping. `StallScenario` is the main abstraction, encoding producer scheduling and expected counters.
Study notes: dependencies are `bt2`, `gdb_helper.py`, `subprocess`, and in-tree `lttngtest` application/session helpers. Risks are strong coupling to internal message classes like `bt2._EventMessageConst` and to GDB-driven SIGKILL semantics; both are brittle if libraries or helper behavior change.
