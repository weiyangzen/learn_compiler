# Research: sources/systemtap/testsuite/systemtap.syscall/handle_at.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/handle_at.c`
Feature-gated coverage for `name_to_handle_at` and `open_by_handle_at`. It creates a file, first probes `handle_bytes` sizing, reallocates the `file_handle`, then opens by handle and runs many invalid-arg cases. Study notes: this is one of the few tests that exercises a two-phase ABI contract, where output buffer sizing changes between calls.
