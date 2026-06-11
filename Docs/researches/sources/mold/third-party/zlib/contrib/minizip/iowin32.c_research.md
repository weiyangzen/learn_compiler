# Research: sources/mold/third-party/zlib/contrib/minizip/iowin32.c

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/iowin32.c`
- Purpose: Windows-specific implementation of the Minizip file callback ABI using Win32 handles instead of stdio.
- Important symbols: `WIN32FILE_IOWIN`, `win32_translate_open_mode`, `win32_open*_file_func`, `win32_read_file_func`, `win32_write_file_func`, `win32_tell64_file_func`, `win32_seek64_file_func`, and `fill_win32_filefunc*`.
- Dependencies/config: depends on `<windows.h>`, `CreateFile`/`CreateFile2`, `ReadFile`, `WriteFile`, `SetFilePointerEx`, and Minizip callback structs.
- Integration role: provides correct 64-bit file positioning and Unicode/ANSI variants for Windows callers, especially for large archives and non-stdio environments.
- Risks: manual heap allocation for `WIN32FILE_IOWIN`; some functions declare unused `mode_fopen`; behavior differs between WinRT-style and classic Win32 APIs; error reporting is numeric `GetLastError()` state only.
- Study notes: the `A` and `W` variants matter because `unzOpen64`/`zipOpen64` accept opaque path pointers when a custom open callback is in use.
