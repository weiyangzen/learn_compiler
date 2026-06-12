# Research: sources/make/src/dir.c

## Purpose

`dir.c` implements GNU Make's directory and file-existence cache. It avoids repeated filesystem scans, tracks files known to be impossible intermediate candidates, provides directory-backed glob hooks, and adapts path handling for DOS, Windows, VMS, OS/2, and case-insensitive filesystems.

## Important APIs/Data Structures

- `struct directory_contents` stores a directory identity, cached file hash, command-count generation, and optionally an open `DIR *`.
- `struct directory` maps a directory name to shared `directory_contents`.
- `struct dirfile` stores a file name, length, impossible marker, and optional `d_type`.
- `dir_file_exists_p(const char *dirname, const char *filename)` checks one filename within one directory.
- `file_exists_p(const char *name)` splits a path and checks archive or directory existence.
- `file_impossible(const char *filename)` records a failed intermediate search.
- `file_impossible_p(const char *filename)` queries that marker.
- `dir_name(const char *dir)` returns the cached canonical directory-name pointer.
- `print_dir_data_base(void)` emits directory-cache diagnostics.
- `dir_setup_glob(glob_t *gl)` installs cache-backed glob callbacks.
- `hash_init_directories(void)` initializes directory hash tables.

## Control Flow

`find_directory` is the cache entry point. It looks up a name-hashed directory, invalidates stale contents when `command_count` has changed, stats the directory, then finds or creates shared contents keyed by device/inode or Windows path metadata. Directory contents are loaded lazily: `dir_contents_file_exists_p` first checks the per-directory file hash, then continues reading from the open directory stream until it finds the requested file or reaches EOF.

When too many directories are open, the code eagerly drains a directory stream and closes it. `file_exists_p`, `file_impossible`, and `file_impossible_p` all split platform-specific path syntax into directory and basename portions before using the cache. Glob integration forces a full read of cached directory contents, then returns synthetic `struct dirent` entries over the hash table.

## Dependencies

The file depends on `debug.h`, `dep.h`, `filedef.h`, `hash.h`, and optionally Windows path utilities. It uses `command_count` from the wider build engine to invalidate directory caches after recipes or `$(file ...)` can mutate the filesystem. It also relies on platform headers and macros for directory entries, stat/lstat behavior, drive paths, VMS file versions, and case folding.

## Integration Points

Implicit rule search and prerequisite parsing use `file_exists_p` and `file_impossible*` to avoid redundant filesystem work. `function.c` uses the glob setup path for `$(wildcard ...)`. File timestamp logic in `filedef.h` and broader file-remake logic depend on directory existence checks being accurate after commands run. Database printing combines directory-cache state with file database diagnostics.

## Risks

Cache invalidation is the central risk. If `command_count` is not incremented after filesystem mutations, stale directory contents can cause missed rebuilds or failed implicit searches. Device/inode sharing is platform-sensitive; Windows falls back to path and timestamp heuristics, with explicit FAT/NTFS handling. Case-insensitive transformations and DOS 8.3 conversion can misrepresent unusual filenames. The synthetic `dirent` returned to glob uses static storage, so callers must not retain it beyond the expected glob callback contract.

## Test/Build Signals

Important tests include wildcard expansion, implicit rule search after generated files appear, failed intermediate search caching, directory database printing, case-insensitive filesystem behavior, DOS/Windows drive and slash parsing, VMS path handling, and rebuilds involving `$(file >...)` or recipes that create/remove files. Cross-platform CI is especially valuable for this file.
