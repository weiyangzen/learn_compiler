# Research: sources/uclibc-ng/include/ftw.h

## Purpose
`ftw.h` declares X/Open file tree walk APIs, including classic `ftw` and extended `nftw`. It defines callback status codes, traversal flags, and large-file variants.

## Important APIs/data structures
Callback typedefs include `__ftw_func_t`, `__ftw64_func_t`, `__nftw_func_t`, `and __nftw64_func_t. struct FTW provides base and level for nftw callbacks. APIs are conditionally declared as ftw`, `ftw64`, `nftw`, `and nftw64. Flags include object types FTW_F`, `FTW_D`, `FTW_DNR`, `FTW_NS`, `optional FTW_SL`, `FTW_DP`, `FTW_SLN`, `traversal options FTW_PHYS`, `FTW_MOUNT`, `FTW_CHDIR`, `FTW_DEPTH`, and GNU action return values.

## Control flow
Callers pass a root directory, callback, descriptor limit, and optional traversal flags. The implementation walks the tree and invokes the callback for each node with stat information and a type flag. Under GNU `FTW_ACTIONRETVAL`, callback return codes can continue, stop, skip a subtree, or skip siblings.

## Dependencies
The header includes `<features.h>`, `<sys/types.h>`, `and <sys/stat.h>. API visibility depends on __UCLIBC_HAS_FTW__`, `__UCLIBC_HAS_NFTW__`, `__USE_XOPEN_EXTENDED`, `__USE_GNU`, `__USE_LARGEFILE64`, `and __USE_FILE_OFFSET64`.

## Integration points
Filesystem tools, cleanup routines, and recursive scanners include this header. It integrates with stat structures, large-file redirection, descriptor budgeting, and symlink traversal policy.

## Risks
The available API surface depends on both standards feature macros and uClibc configuration. Large-file redirects must match the callback stat type. GNU skip semantics only apply when `FTW_ACTIONRETVAL` is requested.

## Test/build signals
Compile tests should cover configurations with and without `__UCLIBC_HAS_FTW__`/`__UCLIBC_HAS_NFTW__`, X/Open extended mode, GNU mode, and large-file mode. Runtime tests should walk sample trees with symlinks, unreadable files, depth-first mode, mount boundaries, and GNU skip/stop callback results.
