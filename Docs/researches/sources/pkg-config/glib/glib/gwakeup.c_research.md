# Research: sources/pkg-config/glib/glib/gwakeup.c

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/gwakeup.c`
Purpose: implements `GWakeup`, a portable cross-thread wakeup primitive that integrates with `g_poll()`.

- Structure: platform split between `_WIN32` and non-Windows. Windows uses a manual-reset event `HANDLE`; Unix uses either `eventfd` or a nonblocking pipe pair in `struct _GWakeup { gint fds[2]; }`.
- Important symbols: `g_wakeup_new()`, `g_wakeup_get_pollfd()`, `g_wakeup_acknowledge()`, `g_wakeup_signal()`, `g_wakeup_free()`.
- Dependencies: intentionally avoids broad GLib header inclusion because this file is shared with GIO/tests; uses `gtypes.h`/`gpoll.h` or `<glib.h>`, plus `glib-unix.h`, `fcntl.h`, optional `<sys/eventfd.h>`, and Windows APIs.
- Integration role: internal signaling mechanism used by GLib main-loop/cancellation machinery to wake polling threads safely.
- Unix behavior: prefers `eventfd` when available; otherwise creates cloexec, nonblocking pipes. `g_wakeup_signal()` is written to be signal-handler-safe on Unix by using `write()` only.
- Risks: `g_wakeup_acknowledge()` drains by repeated `read()` until a short read; error handling is intentionally minimal and would silently stop on some non-EINTR failures. `g_wakeup_free()` warns polling must not still be active. Pipe mode writes one byte; eventfd mode writes `uint64_t`.
- Study notes: the “single include warnings” comment explains why include discipline here is stricter than typical GLib source files.
