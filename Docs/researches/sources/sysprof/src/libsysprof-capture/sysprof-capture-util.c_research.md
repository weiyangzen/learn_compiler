# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-util.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-util.c`
- Purpose: implements the non-Linux/private fallbacks declared in `sysprof-capture-util-private.h`.
- Important symbols/configuration: `_sysprof_getpagesize()`, `_sysprof_pread()`, `_sysprof_pwrite()`, `_sysprof_write()`, `_sysprof_getpid()`, `_sysprof_sendfile()`, `_sysprof_strlcpy()`, `_sysprof_reallocarray()`. Windows code serializes seek+read/write with a global SRW lock.
- Dependencies/integration: used underneath writer flush/save/splice paths and platform helpers. `config.h` and `_WIN32` gates decide which implementations compile.
- Risks/study notes: `_sysprof_sendfile()` fallback has suspicious page-alignment math: `4096 - rpos` should likely be `4096 - (rpos % 4096)`, otherwise non-page-aligned offsets above 4096 can underflow. Overflow-safe `reallocarray` is a good defensive piece worth tracing where dynamic tables are grown.
