# Research: sources/pkgconf/libpkgconf/path.c

## Purpose
`path.c` manages platform-aware lists of filesystem paths used for package search directories, system include/library filters, registry-discovered paths, and path normalization helpers.

## Important APIs/data structures
Exports include `pkgconf_path_add`, `pkgconf_path_prepend`, `pkgconf_path_split`, `pkgconf_path_build_from_environ`, `pkgconf_path_match_list`, `pkgconf_path_copy_list`, `pkgconf_path_prepend_list`, `pkgconf_path_free`, `pkgconf_path_relocate`, `pkgconf_path_trim_basename`, `pkgconf_path_find_basename`, Windows-only `pkgconf_path_build_from_registry`, and `pkgconf_path_is_plausible`. `pkgconf_path_t` stores path text and optional inode/device handles.

## Control flow
Adding/prepending normalizes a path, optionally filters duplicates, and inserts a node. On POSIX-like builds with stat support, duplicate filtering can compare inode/device pairs and resolve symlinks. Splitting tokenizes by platform path separator. Environment building consults the client environment callback then fallback text. Relocation currently normalizes repeated slashes. Basename helpers operate in-place or return a pointer into the original string. Windows registry enumeration appends configured paths.

## Dependencies
The module depends on buffers, lists, client environment lookup, `stdinc.h` platform macros, optional `stat`/`realpath`, and Windows registry APIs.

## Integration points
`client.c` builds search/filter lists here. `pkg.c` uses basename and trim helpers for package IDs, pcfiledir, and prefix relocation. `fragment.c` uses path-list matching for system directory filtering.

## Risks
`pkgconf_path_split` increments its count even if `pkgconf_path_add` filters or fails a node. Inode filtering only runs when `filter` is true and the path exists. `pkgconf_path_trim_basename` mutates the buffer contents.

## Test/build signals
Tests should cover duplicate filtering, nonexistent filtered paths, symlink equivalence, colon/semicolon splitting, environment fallback, basename trimming on POSIX and Windows separators, plausible path detection, and Windows registry enumeration builds.
