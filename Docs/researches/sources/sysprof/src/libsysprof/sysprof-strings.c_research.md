# Research: sources/sysprof/src/libsysprof/sysprof-strings.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-strings.c`
Purpose: thread-safe, refcounted string pool implementation. Important symbols/config: `GHashTable` keyed by string content, `GMutex`, atomic rc-box lifetime, and `sysprof_strings_get()` which interns or reuses a `GRefString` then acquires an extra caller ref. Dependencies: GLib hash/mutex and `GRefString`. Integration: reduces duplicated storage for repeated mount/path/etc. strings and enables cheap length retrieval from refstrings. Risk/study note: locking is coarse-grained per pool instance, so high-contention callers would serialize here.
