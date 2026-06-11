# Research: sources/lttng-tools/tests/regression/ust/ust-constructor/ust_constructor_common.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-constructor/ust_constructor_common.py`
Purpose: shared trace capture and validation framework plus the full expected-event catalogs for constructor/destructor tests. It also probes `uses_heap` at import time to mark some C/C++ events as `may_fail`.
Study notes: key functions are `capture_trace()` and `validate_trace()`; key data are `expected_events_*` arrays with per-event `name`, `msg`, `count`, and optional `may_fail`. Risks: import-time subprocess execution is side-effectful, and `validate_trace()` mutates the passed expectations in place.
