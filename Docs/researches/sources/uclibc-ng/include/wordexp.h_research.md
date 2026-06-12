# Research: sources/uclibc-ng/include/wordexp.h

## Purpose
Declares POSIX shell-style word expansion interfaces.

## Important APIs/Data Structures
Defines expansion flags `WRDE_DOOFFS`, `WRDE_APPEND`, `WRDE_NOCMD`, `WRDE_REUSE`, `WRDE_SHOWERR`, `and WRDE_UNDEF`, `plus internal aggregate __WRDE_FLAGS. Defines wordexp_t with we_wordc`, `we_wordv`, `and we_offs. Defines error codes such as WRDE_NOSPACE`, `WRDE_BADCHAR`, `WRDE_BADVAL`, `WRDE_CMDSUB`, `and WRDE_SYNTAX`, `with WRDE_NOSYS in X/Open mode. Declares wordexp and wordfree`.

## Control Flow
The header is guarded, includes `size_t`, declares enums and the result structure, then exposes the two public functions.

## Dependencies
Depends on `features.h and stddef.h. It uses __BEGIN_DECLS`, `__restrict`, `__THROW`, `and libc_hidden_proto`.

## Integration Points
Connects applications to the libc word expansion implementation and exposes a hidden internal prototype for `wordfree`.

## Risks
`wordexp` semantics involve shell syntax, command substitution, memory ownership, and environment expansion; callers rely on these flags matching implementation behavior. Incorrect `WRDE_APPEND` or `WRDE_REUSE` handling can leak or corrupt `we_wordv`.

## Test/Build Signals
Runtime tests should cover quoting, globbing, variable expansion, undefined variables, command-substitution blocking, append/reuse behavior, and cleanup through `wordfree`.
