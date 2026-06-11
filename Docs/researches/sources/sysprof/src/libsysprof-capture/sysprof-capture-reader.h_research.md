# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-reader.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-reader.h`
- Purpose: public reader API for iterating a sysprof capture file/frame stream and extracting typed frame views.
- Important symbols/configuration: `SysprofCaptureReader` lifecycle (`new`, `new_from_fd`, `copy`, `ref`, `unref`), stream navigation (`skip`, `peek_type`, `peek_frame`, `reset`), metadata access (`get_filename`, `get_time`, `get_start_time`, `get_end_time`, `get_stat`/`set_stat`), typed readers for every frame kind, plus file helpers (`find_file`, `list_files`, `read_file_fd`).
- Dependencies/integration: depends on the on-disk structs from `sysprof-capture-types.h`, version gating via `sysprof-version-macros.h`, and writer interop via `splice()`/`save_as()`. `SysprofCaptureJitmapIter` is an opaque iterator ABI for decoding `SysprofCaptureJitmap`.
- Risks/study notes: typed read functions return `const` frame pointers, which strongly suggests borrowed storage owned by the reader; callers should not assume persistence across later reads/reset. API grows by version (`_3_36`, `_3_40`), so consumers need matching `SYSPROF_VERSION_MAX_ALLOWED`.
