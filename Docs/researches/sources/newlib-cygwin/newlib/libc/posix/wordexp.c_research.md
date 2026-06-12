# Research: sources/newlib-cygwin/newlib/libc/posix/wordexp.c

## Purpose
Implements `wordexp` by delegating shell word expansion to `/bin/bash --wordexp`, with optional protected mode for command-substitution rejection.

## Important APIs/Data Structures
`wordexp`, `wordexp_t`, `ext_wordv_t`, `ewords_entry`, `WRDE_*` flags, two pipes for stdout/stderr, and `MAXLINELEN`.

## Control Flow
The function handles `WRDE_REUSE`, `WRDE_APPEND`, and `WRDE_DOOFFS`, allocates or grows the extended word vector, forks, wires child stdout/stderr to pipes, execs bash, classifies stderr as syntax/bad-character/command-substitution errors, reads word and byte counts from stdout, stores all expanded words in an `ewords_entry`, updates `we_wordc`, and waits for the child before returning.

## Dependencies
`wordexp.h`, `wordexp2.h`, `sys/queue.h`, `pipe`, `fork`, `dup2`, `execl`, `fdopen`, `fgets`, `fread`, `waitpid`, `realloc`, and `/bin/bash` support for `--wordexp` and `--protected`.

## Integration Points
Pairs with `wordfree.c` for freeing the extended allocation and exposes the POSIX `wordexp` API when `_NO_WORDEXP` is not defined.

## Risks
Runtime depends on a specific bash feature set and absolute `/bin/bash`. Error classification parses shell text, which is fragile. A `realloc` failure after pipe setup can leak open fds on one early return path, and `WRDE_UNDEF` is documented as unsupported.

## Test/Build Signals
Compiled only when `_NO_WORDEXP` is not defined. Tests need a bash-capable environment and should cover append/reuse/offset behavior, syntax errors, `WRDE_NOCMD`, `WRDE_SHOWERR`, and freeing with `wordfree`.
