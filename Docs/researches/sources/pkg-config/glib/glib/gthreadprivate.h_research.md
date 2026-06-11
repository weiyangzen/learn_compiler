# Research: sources/pkg-config/glib/glib/gthreadprivate.h

Source group: `group-007623-0c5d3e3fb48a`
Grouped report: `Docs/researches/groups/group-007623-0c5d3e3fb48a_research.md`

## `sources/pkg-config/glib/glib/gthreadprivate.h`
Purpose: internal thread-runtime declarations shared between `gthread.c` and the platform backends.

Important symbols/configuration:
- `GRealThread` extends public `GThread` with `ref_count`, `ours`, `name`, and `retval`.
- Declares backend hooks: `g_system_thread_new/free/wait/exit/set_name`.
- Declares internal entry points: `g_thread_new_internal()` and `g_thread_proxy()`.

Dependencies/integration:
- Includes `deprecated/gthread.h`, indicating this header is private/internal and tied to GLib’s internal struct view of `GThread`.
- Central bridge between public thread abstractions and OS-specific implementations.

Risks:
- `GRealThread` layout is private but load-bearing across multiple C files; any ABI drift between this header and backend casting code would be catastrophic.
- `ours` is the key guard separating GLib-created threads from foreign threads; misuse would break join/exit behavior.

Study notes:
- This file is the narrow waist of the threading subsystem: public API above, per-platform thread machinery below.
