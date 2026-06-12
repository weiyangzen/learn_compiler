# Research: sources/uclibc-ng/include/fts.h

## Purpose
`fts.h` declares the BSD file tree traversal interface. It provides stateful directory descent APIs returning `FTSENT` nodes from an `FTS` traversal handle.

## Important APIs/data structures
`FTS stores traversal state including current node`, `child list`, `sort array`, `root descriptor`, `path buffer`, `comparison callback`, `and option flags. FTSENT describes each visited object with parent/link pointers`, `path/name fields`, `inode/device/link metadata`, `stat pointer`, `info code`, `flags`, `and caller-owned pointer/number slots. APIs are fts_open`, `fts_read`, `fts_children`, `fts_set`, `and fts_close`.

## Control flow
Callers open traversal with `fts_open(paths`, `options`, `compar)`, `repeatedly call fts_read to receive preorder`, `file`, `error`, `and postorder nodes`, `optionally call fts_children to inspect child lists`, `and use fts_set with instructions such as FTS_SKIP`, `FTS_FOLLOW`, `or FTS_AGAIN` to control subsequent descent.

## Dependencies
It includes `<features.h>` and `<sys/types.h>`. The `FTSENT` structure references `struct stat` through a pointer. The header intentionally rejects `__USE_FILE_OFFSET64` with a preprocessor error because this interface is incompatible with transparent LFS redirection.

## Integration points
Recursive filesystem utilities use this API for directory walking. It integrates with `stat`, `chdir`, file descriptors, symlink policy, device boundary checks, and caller sorting.

## Risks
The explicit incompatibility with `_FILE_OFFSET_BITS=64` is a build-time trap for modern code. Traversal state includes file descriptors and optional `chdir`, so misuse can affect process working directory or descriptor limits. Cycles and symlink policy must be handled carefully by implementation and callers.

## Test/build signals
Compile tests should verify that normal includes succeed and `_FILE_OFFSET_BITS=64 fails as expected. Runtime tests should walk trees with files`, `directories`, `unreadable entries`, `symlinks`, `cycles`, `sorting callbacks`, `FTS_NOCHDIR`, `FTS_PHYSICAL`, `FTS_LOGICAL`, `and FTS_SKIP`.
