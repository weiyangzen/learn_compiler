# Research: sources/pkg-config/glib/glib/giounix.c

Source group: `group-007615-5260e84d2611`
Grouped report: `Docs/researches/groups/group-007615-5260e84d2611_research.md`

## `sources/pkg-config/glib/glib/giounix.c`
- Purpose: Unix `GIOChannel` backend for file descriptors, implementing read/write/seek/close plus `GSource` watch integration.
- Important symbols: `GIOUnixChannel` wraps `GIOChannel` + `fd`; `GIOUnixWatch` embeds `GSource` + `GPollFD`; `unix_channel_funcs` installs the backend vtable; `g_io_watch_funcs` drives source lifecycle.
- Dependencies/config: Uses POSIX `read/write/lseek/close/fcntl/fstat`, GLib error translation (`g_io_channel_error_from_errno`, `g_file_error_from_errno`), and GLib main-loop polling.
- Integration role: `g_io_channel_new_file()` parses stdio-like modes (`r/w/a/+`), opens via `g_open()`, infers seekability/readability/writeability, and returns a channel used by the generic `GIOChannel` layer. `g_io_channel_unix_new()` adapts an existing fd.
- Risks: `g_io_unix_set_flags()` writes only `O_APPEND`/nonblocking bits via `F_SETFL`, which can clobber unrelated status flags instead of preserving existing ones. `g_io_unix_close()` always closes the fd; correctness depends on `close_on_unref` policy higher up. Watch readiness combines internal buffer state with poll state, so behavior depends on `g_io_channel_get_buffer_condition()`.
- Study notes: `read()` caps `count` to `SSIZE_MAX`; `EINTR` retries and `EAGAIN` maps to `G_IO_STATUS_AGAIN`. `g_io_unix_get_flags()` also mutates `channel->is_readable/is_writeable`, so flag queries refresh channel capability metadata.
