# Research: sources/lttng-tools/tests/regression/ust/ust-dl/test_ust-dl.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/test_ust-dl.py`
Purpose: integration test for `liblttng-ust-dl.so` preload instrumentation. It verifies expected `lttng_ust_dl:*` and `lttng_ust_lib:*` events and that each test library loads exactly once.
Study notes: important configuration is `LD_PRELOAD=...liblttng-ust-dl.so` and `LD_LIBRARY_PATH` pointing at the builddir test libs; `have_dlmopen` is detected via `ctypes`. Risks: event counts are only lower-bounded, not exact, and the test depends on loader semantics and path names remaining stable.
