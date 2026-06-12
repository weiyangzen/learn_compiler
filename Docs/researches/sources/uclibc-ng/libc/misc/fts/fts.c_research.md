# Research: sources/uclibc-ng/libc/misc/fts/fts.c

## Purpose
`fts.c` implements the BSD file tree stream API for walking one or more roots with preorder/postorder directory reporting, optional sorting, symlink policy, mount restrictions, and descriptor-safe directory changes.

## Important APIs/Data Structures
- Public APIs: `fts_open`, `fts_read`, `fts_children`, `fts_set`, `and fts_close`.
- Core structures are `FTS` stream state and linked `FTSENT` nodes from `<fts.h>`.
- Internal helpers include `fts_alloc`, `fts_build`, `fts_lfree`, `fts_load`, `fts_maxarglen`, `fts_padjust`, `fts_palloc`, `fts_sort`, `fts_stat`, `and fts_safe_changedir`.
- Options and state include `FTS_LOGICAL`, `FTS_PHYSICAL`, `FTS_NOCHDIR`, `FTS_COMFOLLOW`, `FTS_NOSTAT`, `FTS_XDEV`, `FTS_SEEDOT`, `FTS_NAMEONLY`, `FTS_STOP`, `FTS_DONTCHDIR`, `and FTS_SYMFOLLOW`.
- `fts_info values include FTS_D`, `FTS_DP`, `FTS_DNR`, `FTS_ERR`, `FTS_F`, `FTS_NS`, `FTS_NSOK`, `FTS_SL`, `FTS_SLNONE`, `FTS_DC`, `and FTS_DOT`.

## Control Flow
`fts_open` validates options, allocates stream/path storage, builds a root list, optionally sorts it, installs a dummy current node, and saves the original directory fd unless `FTS_NOCHDIR` is active. `fts_read` is the traversal engine: it honors user instructions, visits directories in preorder, builds children with `fts_build`, moves across sibling lists, returns to parents for postorder, and restores directory context through fds or safe `..` transitions. `fts_children` builds or returns a child list for the current directory, optionally names-only. `fts_close` frees current/child lists, sort arrays, path buffers, and restores the original directory.

## Dependencies
- POSIX file APIs: `open`, `fchdir`, `opendir`, `readdir`, `closedir`, `stat`, `lstat`, `fstat64`, `qsort`, and allocation functions.
- Directory entry macros such as `_D_EXACT_NAMLEN` and optional `d_type` support.
- Large-file support through `_lfs_64.h` and `struct stat64` in safe chdir checks.
- Caller-supplied comparison callback for sorted traversal.

## Integration Points
- Provides libc traversal support used by programs such as find-like utilities and tree walkers.
- Interacts with `glob`, `ftw`, and application code through shared filesystem semantics, though it is a separate API.
- Depends on libc errno behavior via `__set_errno` and on build gating from the FTS make rules.

## Risks
- Path storage is shared among live `FTSENT`s; `fts_padjust` must update every retained pointer after reallocation.
- `fts_safe_changedir` prevents races by checking device/inode before `fchdir`; weakening it can introduce traversal confusion under concurrent renames.
- Cycle detection is linear through ancestors and can be costly in deep trees or symlink-heavy logical walks.
- `FTS_NOSTAT` optimization changes available metadata and relies on link counts and `d_type` hints.
- `fts_pathlen` is bounded by `USHRT_MAX` for `FTSENT`, so long paths must fail with `ENAMETOOLONG` rather than wrap.
- Descriptor handling for followed symlink directories and original cwd restoration is error-prone.

## Test/Build Signals
- Build requires `UCLIBC_HAS_FTS` to add `fts.o`.
- Tests should cover multiple roots, sorted and unsorted traversal, `FTS_NOCHDIR`, `FTS_LOGICAL`, `FTS_PHYSICAL`, `FTS_COMFOLLOW`, `FTS_FOLLOW`, `FTS_SKIP`, `FTS_AGAIN`, mount crossing, dot entries, long paths, unreadable directories, cycles, and symlink-to-missing-file cases.
- Runtime signals include correct preorder/postorder ordering, `errno==0` at EOF, no cwd leak after close, and no use-after-realloc path pointers.
