# Research: sources/pkg-config/glib/glib/gtester.c

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gtester.c`
- Purpose: standalone GLib test runner that launches test binaries, streams `GTest` log protocol output, and writes an XML-like report.
- Important symbols/configuration: global mode flags (`gtester_quiet`, `subtest_mode_fatal`, `subtest_mode_perf`, etc.); CLI parsing in `parse_args()`; subprocess launch in `launch_test_binary()` using `g_unix_open_pipe()` plus `g_spawn_async_with_pipes()`; log decoding through `GTestLogBuffer` and `child_report_cb()`.
- Dependencies: `glib.h`, `glib-unix.h`, `gstdio.h`, Unix process APIs, main-loop APIs (`GIOChannel`, `g_io_add_watch_full`, child watches), and the spawn/string helpers from this subset.
- Integration role: consumer of GLib’s subprocess and string infrastructure, and bridge between test binaries and machine-readable logs. It injects `--GTestLogFD`, seed, path filters, skip counts, and mode flags into spawned test programs.
- Risks: `log_fd` defaults to `-1`, yet `test_log_printfe()` always writes to it, so running without `-o` appears to produce EBADF writes instead of falling back to stdout/stderr; `unset_cloexec_fdp()` clears all fd flags with `F_SETFD, 0`, not just `FD_CLOEXEC`; code uses raw `close()`/`write()`/`kill()` paths with minimal recovery and heavy global mutable state.
- Study notes: if a test binary dies mid-case, `launch_test()` detects an unclosed testcase and restarts the binary with `--GTestSkipCount` to continue remaining cases; `child_report_cb()` handles partial/nonblocking protocol reads and only stops once EOF/hangup is convincing; `main_selftest()` provides a built-in smoke test path.
