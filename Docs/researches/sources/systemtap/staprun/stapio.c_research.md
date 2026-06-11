# Research: sources/systemtap/staprun/stapio.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/stapio.c`
Purpose: main entry point for the unprivileged I/O-side runtime process.

Important symbols/configuration:
- Sets line buffering on `stderr` to keep multi-process diagnostics atomic at write granularity.
- Initializes locale/NLS, signals, parses args, optionally marks inherited `relay_basedir_fd` close-on-exec.
- Parses module path/options, then runs `init_stapio()` and `stp_main_loop()`.

Dependencies:
- `staprun.h`, all shared runtime helpers from `common.c`, `mainloop.c`, `relay.c`, `ctl.c`.

Integration role:
- Executed by `staprun` after privileged module setup; owns control-channel protocol and trace handling for the active session.

Risks:
- Assumes argument layout reserved by `staprun`; module options start at index 3 here because some slots are reserved upstream.
- Exits immediately on any relay-basedir `FD_CLOEXEC` failure, since leaking that fd across exec boundaries would be security-sensitive.

Study notes:
- `stapio` is intentionally thin; most behavior is delegated to shared helpers and the main loop.
