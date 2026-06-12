# Research: sources/newlib-cygwin/winsup/cygwin/glob.cc

## Purpose
Implements BSD/FreeBSD-derived `glob(3)` and `globfree` with Cygwin-specific case-insensitive matching support, multibyte/wide-character handling, brace expansion, tilde expansion, collation-aware bracket expressions, and alternate directory functions.

## Important APIs/Data Structures
Public APIs are `glob` and `globfree`. Internal `Char` encodes wide characters plus meta/protection bits such as `M_ALL`, `M_ONE`, `M_SET`, `M_RNG`, `M_NAMED`, `M_EQUIV`, and `M_COLL`. Important helpers include `globexp1`, `globexp2`, `globtilde`, `glob0`, `glob1`, `glob2`, `glob3`, `globextend`, `match`, `g_opendir`, `g_lstat`, `g_stat`, and `g_Ctoc`.

## Control Flow
`glob` converts the input pattern into `Char`, respecting escaped characters unless `GLOB_NOESCAPE` is set, then either expands braces or compiles the pattern. `glob0` performs tilde expansion, translates wildcard syntax to meta tokens, and delegates to `glob1`. `glob2` walks literal path segments, while `glob3` opens directories and recurses over matching entries. Matches are appended with `globextend`, optionally sorted with `qsort`, and released by `globfree`.

## Dependencies
The file uses libc directory, stat, passwd, locale/collation, multibyte conversion, and allocation APIs. Cygwin-specific behavior depends on `winsup.h`, `ignore_case_with_glob`, and collation helpers from `collate.h`.

## Integration Points
This is the libc glob implementation used by shells and applications through `<glob.h>`. `GLOB_ALTDIRFUNC` integrates with caller-supplied directory/stat functions. Tilde expansion integrates with passwd lookups and `$HOME`.

## Risks
Complex areas include multibyte error handling, path length bounds, recursive `*`/brace expansion, collation ranges, and memory ownership in `gl_pathv`. Case-insensitive matching is global and Cygwin-specific. `GLOB_LIMIT` and `MAXPATHLEN` bounds protect resource use but can change observable failures.

## Test/Build Signals
Tests should cover escaped metacharacters, `GLOB_NOESCAPE`, `GLOB_BRACE`, `GLOB_TILDE`, bracket classes/equivalence/collation, dotfile matching, `GLOB_MARK`, `GLOB_NOCHECK`, `GLOB_NOMAGIC`, alternate directory callbacks, invalid multibyte sequences, and case-insensitive Cygwin mode.
