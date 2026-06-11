# Research: sources/pkg-config/glib/glib/gpoll.c

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gpoll.c`
Implements `g_poll()` as a portability layer over `poll(2)`, Windows wait APIs, or a `select()` emulation. Build-time switches (`HAVE_POLL`, `G_OS_WIN32`, `GLIB_HAVE_SYS_POLL_H`, `BROKEN_POLL`) choose the backend; the Windows path translates `GPollFD` handles through `WaitForMultipleObjectsEx`/`MsgWaitForMultipleObjectsEx`, while the Unix fallback builds `fd_set`s for `select()`. Integration role is low-level main-loop waiting, especially for `GMainContext`. Risks/study notes: semantics differ sharply on Windows (`fd` is a HANDLE or `G_WIN32_MSG_HANDLE`, not a CRT fd), and backend differences affect timeout behavior, supported descriptors, and debug observability.
