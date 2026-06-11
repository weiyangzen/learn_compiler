# Research: sources/sysprof/src/libsysprof/sysprof-muxer-source.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-muxer-source.c`
Purpose: custom `GSource` that reads raw capture frames from an FD and appends them to a `SysprofCaptureWriter`. Important symbols/config: internal buffer with `begin/end/capacity/to_skip`; skips initial `SysprofCaptureFileHeader`, enforces 64-bit frame alignment, and forwards frames via `_sysprof_capture_writer_add_raw()`. Dependencies: GLib main-loop/unix-fd APIs, `sysprof-capture.h`, POSIX `read()`/`memmove()`. Integration: likely used to merge live unwind/proxy streams into a single capture. Risks/study notes: dispatch never handles EOF/error specially and always returns `G_SOURCE_CONTINUE`, so closed/error FDs can spin; `sysprof_muxer_source_size()` returns `gboolean` despite computing a byte count; finalizer frees `buffer.begin` instead of the original allocation pointer, which is unsafe once `begin` has advanced.
