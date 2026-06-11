# Research: sources/mold/third-party/xxhash/cli/xsum_os_specific.c

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/xxhash/cli/xsum_os_specific.c`
- Purpose: platform abstraction layer for console detection, binary mode, UTF-8-safe file/console I/O, file metadata, and Windows argument conversion.
- Important symbols/config: `XSUM_isConsole`, `XSUM_setBinaryMode`, `XSUM_fopen`, `XSUM_vfprintf`, `XSUM_isDirectory`, `XSUM_getFileSize`; on Windows, helpers `XSUM_widenString`, `XSUM_narrowString`, `XSUM_convertArgv`, `XSUM_wmain`; on non-Windows, optional `main()` shim calls `XSUM_main`.
- Dependencies/integration: depends on `xsum_config.h` feature decisions and implements the contract declared in `xsum_os_specific.h`. Emscripten/Node, POSIX, DOS/OS2, Windows, and OpenBSD each have custom branches.
- Risks: cross-platform I/O code is inherently fragile. Windows has multiple execution paths (`wmain` vs `main` + `__wgetmainargs`), and UTF-8 console/file correctness depends on these branches staying aligned.
- Study notes: this file is the key to understanding why `xxhsum` can keep UTF-8 internally while still behaving correctly on Windows terminals and filenames.
