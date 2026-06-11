# Research: sources/systemtap/testsuite/systemtap.syscall/kexec_load.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/kexec_load.c`
Covers `kexec_load` and optionally `kexec_file_load`, after explicitly dropping `CAP_SYS_BOOT` via `capget`/`capset` to prevent success. It tests valid-looking but permission-denied loads plus a wide invalid-argument matrix for entry, segments, flags, fds, cmdline pointer, and length. Study notes: interesting because it combines capability manipulation with syscall coverage to force safe failure paths.
