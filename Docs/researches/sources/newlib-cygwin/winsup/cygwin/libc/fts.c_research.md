# Research: sources/newlib-cygwin/winsup/cygwin/libc/fts.c

## Purpose

`fts.c` implements the Cygwin libc file-tree stream API imported from BSD. It owns traversal state, path-buffer growth, directory entry allocation, sorting, safe directory changes, and status classification for callers such as `ftw()` and `nftw()`.

## Important APIs/Data Structures

Public entry points are `fts_open`, `fts_close`, `fts_read`, `fts_children`, `fts_set`, `fts_get_clientptr`, `fts_get_stream`, and `fts_set_clientptr`. Core structures are `FTS`, `FTSENT`, and the private wrapper `struct _fts_private`, which adds cached `statfs` data and link-count reliability state. Key flags include `FTS_LOGICAL`, `FTS_PHYSICAL`, `FTS_NOCHDIR`, `FTS_NOSTAT`, `FTS_XDEV`, `FTS_NAMEONLY`, and `FTS_STOP`.

## Control Flow

`fts_open` validates options, allocates a stream, creates root `FTSENT` records, optionally sorts roots, and saves the original directory when chdir-based traversal is allowed. `fts_read` is the state machine: it handles user instructions, preorder directory visits, child-list construction, sibling advancement, postorder directory visits, and return-to-parent logic. `fts_build` reads a directory, allocates child entries, performs optional stat avoidance, and sorts entries. `fts_stat` maps `stat` or `lstat` results to `FTS_*` states and detects cycles by walking ancestors.

## Dependencies

The implementation depends on BSD libc headers, Cygwin `winsup.h`, POSIX directory and file APIs, `statfs`, `reallocf`, `qsort`, `opendir`, `readdir`, `fchdir`, `open`, `close`, `stat`, and `lstat`. Cygwin-specific code uses `strlen(dp->d_name)` and treats directory link counts as reliable except when Cygwin reports one link.

## Integration Points

This file is the traversal engine behind the listed `ftw.c` and `nftw.c` wrappers. It also exposes client-pointer helpers expected by `fts.h` macros and preserves BSD behavior for tools that need logical or physical tree walks.

## Risks

The highest-risk areas are path-buffer reallocation with embedded pointers, chdir recovery, symlink-follow file descriptors, cycle detection, and error preservation around `fts_close`. `FTS_NOCHDIR` changes exposed pathnames, and `FTS_NOSTAT` can return `FTS_NSOK` with no stat data. Link-count stat avoidance is filesystem-sensitive.

## Test/Build Signals

Build coverage should compile this as part of Cygwin libc with `fts.h` and Cygwin namespace mappings. Behavioral tests should cover empty arguments, long paths, symlink loops, mount boundaries, permission-denied directories, sorted traversal, `fts_children(FTS_NAMEONLY)`, and interactions with `ftw` and `nftw`.
