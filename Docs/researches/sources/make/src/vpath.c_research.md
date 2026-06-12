# Research: sources/make/src/vpath.c

## Purpose

`vpath.c` implements GNU Make's pattern-based file search paths: selective `vpath` directives, global `VPATH`, `GPATH`, VPATH lookup, and database printing.

## Important APIs and Data Structures

- `struct vpath` stores a linked-list node with pattern, percent position, pattern length, null-terminated search path, and maximum directory length.
- Static lists are `vpaths` for selective paths, `general_vpath` for `VPATH`, and `gpaths` for `GPATH`.
- `build_vpath_lists()` finalizes directive order and builds `VPATH`/`GPATH` from expanded variables.
- `construct_vpath_list(pattern, dirpath)` adds or removes path lists.
- `gpath_search(file, len)` checks whether a directory is in `GPATH`.
- `vpath_search(file, mtime_ptr, vpath_index, path_index)` searches matching paths for a file.
- `print_vpath_data_base()` emits diagnostic database output.

## Control Flow

Selective `vpath` directives are first accumulated in reverse order, then `build_vpath_lists()` reverses them to preserve makefile order. It expands `VPATH` and `GPATH`, temporarily reuses `construct_vpath_list()` to parse them as `%` patterns, then stores them separately.

`construct_vpath_list()` can remove matching paths or parse a separator/blank-delimited directory list. It canonicalizes Windows VPATH delimiters when needed, strips trailing slashes except roots, ignores `.`, caches directory names, and records max entry length.

`vpath_search()` rejects absolute paths, scans selective patterns with `pattern_matches()`, then scans `general_vpath`. `selective_vpath_search()` builds candidate names, consults make's file database, probes the directory cache and filesystem, returns cached names, and records modification time plus path indexes.

## Dependencies

The file depends on `makeint.h`, `filedef.h`, `variable.h`, Windows `pathstuff.h` when enabled, the directory cache (`dir_name()`, `dir_file_exists_p()`), file lookup, pattern matching, `stat()`, and string cache APIs.

## Integration Points

VPATH lookup feeds implicit rule resolution and prerequisite discovery. `GPATH` affects whether discovered pathnames are retained. `VPATH` and `GPATH` variables come from `variable.c`, and path results are interned through the string cache for use by file/remake logic.

## Risks

Search order is user-visible and depends on reversing the selective list only once. Directory parsing differs across POSIX, DOS paths, Windows, and VMS. Directory cache hits are verified with `stat()` to avoid stale existence data, but makefile-mentioned files can bypass normal existence checks under specific target rules. Incorrect `mtime_ptr` handling can affect rebuild decisions.

## Test and Build Signals

Signals include VPATH/vpath order tests, pattern matching tests, `GPATH` retention behavior, missing and stale directory-cache cases, modification-time propagation, absolute-path rejection, database printing, and platform path separator tests for Windows, DOS-like paths, and VMS.
