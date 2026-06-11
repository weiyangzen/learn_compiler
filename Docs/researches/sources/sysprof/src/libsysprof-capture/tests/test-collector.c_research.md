# Research: sources/sysprof/src/libsysprof-capture/tests/test-collector.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/test-collector.c`
- Purpose: verifies `sysprof_collector_is_active()` recognizes control-FD mode without requesting a mapped ring.
- Important symbols/config: `SYSPROF_CONTROL_FD` env var drives behavior; test asserts peer socket has no pending data via `poll()`.
- Dependencies/integration: Unix-only path using `socketpair()`, `poll()`, and GLib test framework; non-Unix builds skip.
- Risks/study notes: this is a protocol-side effect test, not a data-path test; if collector implementation ever starts proactive negotiation on activation, this test will fail.
