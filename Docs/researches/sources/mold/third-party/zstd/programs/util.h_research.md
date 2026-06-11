# Research: sources/mold/third-party/zstd/programs/util.h

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/programs/util.h`
Purpose: public utility API and portability macros. Key declarations: large-file `UTIL_fseek`, sleep/priority macros, `stat_t` abstraction, path separator/`STRDUP`, file-stat APIs, console helpers, `FileNamesTable`, directory-expansion support macros, and CPU-count APIs. Dependencies: `platform.h`, libc/sys headers, `../lib/common/mem.h`. Integration: primary shared header across CLI and auxiliary tools. Risks/study notes: comments encode important ownership/lifetime rules for `FileNamesTable`; callers must respect table capacity when using `UTIL_refFilename()`.
