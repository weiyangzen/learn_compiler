# Research: sources/musl/src/regex/glob.c

## Purpose
Implements POSIX `glob`, expanding pathname patterns using directory traversal, `fnmatch`, allocation of `gl_pathv`, and optional callbacks. The source is 308 lines and belongs to the `regex` portion of the requested subset.

## Important APIs/data structures
- `glob`: `int glob(const char *restrict pat, int flags, int (*errfunc)(const char *path, int err), glob_t *restrict g)`.
- `globfree`: `void globfree(glob_t *g)`.
- Internal helpers: `append`, `do_glob`, `ignore_err`, `freelist`, `sort`, `expand_tilde`.
- Data structures declared or shaped here: `match`, `stat`, `dirent`, `passwd`.
- Important macros/constants: `_BSD_SOURCE`.
- ABI/error constants referenced: `FNM_NOESCAPE`, `FNM_PERIOD`, `GLOB_ABORTED`, `GLOB_APPEND`, `GLOB_DOOFFS`, `GLOB_ERR`, `GLOB_MARK`, `GLOB_NOCHECK`, `GLOB_NOESCAPE`, `GLOB_NOMATCH`, `GLOB_NOSORT`, `GLOB_NOSPACE`, `GLOB_PERIOD`, `GLOB_TILDE`, `GLOB_TILDE_CHECK`.

## Control flow
- Control flow includes about 64 visible branch/loop constructs, 28 returns, and 0 `goto` edges, so error exits and cleanup paths are part of the core behavior.
- A `switch` dispatch is present, so behavior depends on enumerated families/flags/opcodes rather than a single linear path.
- For the regex/pattern engine, parsing or execution progresses through nested helper routines; preserving invariants between parsed nodes, tags, and match-state transitions is more important than individual branch order.

## Dependencies
- Included headers: `<glob.h>`, `<fnmatch.h>`, `<sys/stat.h>`, `<dirent.h>`, `<limits.h>`, `<string.h>`, `<stdlib.h>`, `<errno.h>`, `<stddef.h>`, `<unistd.h>`, `<pwd.h>`.
- Observable helper/library calls: `malloc`, `realloc`, `free`, `memcpy`, `strlen`, `strcmp`, `strchr`, `qsort`, `glob`, `fnmatch`.
- Memory-management calls present: `malloc`, `realloc`, `free`.

## Integration points
- Calls other symbols in this listed subset such as `fnmatch` from `sources/musl/src/regex/fnmatch.c`, `getpwnam_r` from `sources/musl/src/passwd/getpw_r.c`, `getpwuid_r` from `sources/musl/src/passwd/getpw_r.c`.
- Integrates with POSIX regex/glob/fnmatch APIs and with applications expecting stable pattern syntax, match results, and allocation/error behavior.

## Risks
- Pattern engines are vulnerable to parser corner cases, locale/multibyte handling, allocation failure paths, and exponential behavior if invariants break.
- Allocation and cleanup paths must be audited for leaks, double frees, and correct partial-result cleanup on early errors.
- Error mapping is ABI-visible; incorrect `errno`, `h_errno`, `EAI_*`, `REG_*`, or status propagation will surface in conformance tests.
- Malformed patterns, multibyte boundaries, and large repetitions are high-risk inputs for parser correctness and excessive CPU or memory use.

## Test/build signals
- Build signal: compiling `sources/musl/src/regex/glob.c` with its included headers exercises whether extracted prototypes, macros, and conditional syscall paths remain consistent.
- Conformance signal: cover the referenced ABI constants/flags (`FNM_NOESCAPE`, `FNM_PERIOD`, `GLOB_ABORTED`, `GLOB_APPEND`, `GLOB_DOOFFS`, `GLOB_ERR`, `GLOB_MARK`, `GLOB_NOCHECK`) through success and failure cases.
- Runtime signal: pattern tests should cover literals, classes, anchors, alternation, repetition bounds, multibyte input, no-match behavior, and allocation/error cases.
