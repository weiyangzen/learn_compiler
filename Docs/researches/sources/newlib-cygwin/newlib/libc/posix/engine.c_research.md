# Research: sources/newlib-cygwin/newlib/libc/posix/engine.c

## Purpose
`engine.c` is the reusable Henry Spencer regular-expression matching engine. It is intentionally included by `regexec.c` under different macro definitions so the same algorithm can run with small bitset states or large allocated state vectors.

## Important APIs/data structures
The central data structure is `struct match`, which carries the compiled `re_guts`, execution flags, match arrays, string bounds, backreference state, and state sets. Static engine functions include `matcher`, `fast`, `slow`, `dissect`, `backref`, and `step`. Debug builds add `print`, `at`, and `pchar`.

## Control flow
`matcher` prepares string bounds, optionally prescreens for a required literal using either Boyer-Moore jump tables or a simple scan, initializes state storage, then uses `fast` to find a candidate end position. If submatch details or backreferences are needed, it uses `slow`, `dissect`, and `backref` to reconstruct captures and validate backreferences. `step` advances an NFA state set over one input code, handling anchors, word boundaries, ordinary characters, character classes, and special non-character sentinels.

## Dependencies
The file is not compiled standalone. It depends on `regexec.c` defining state representation macros such as `states`, `CLEAR`, `SET1`, `FWD`, `BACK`, `STATESETUP`, and function-name prefixes `SNAMES` or `LNAMES`. It also depends on `regex2.h` for `struct re_guts`, strip opcodes, and state types.

## Integration points
`regexec.c` includes this file twice to create `smatcher` and `lmatcher`, then dispatches between them based on compiled expression size. The engine consumes compiled regex strips produced by `regcomp.c` and frees nothing itself except temporary state storage through macro hooks.

## Risks
Because this is macro-included C, local names and macro contracts are fragile. Backreference and submatch reconstruction are complex and can have exponential behavior on difficult patterns. The prescreen literal optimization must not reject valid matches when `REG_STARTEND`, anchors, or offsets are involved.

## Test/build signals
Regex test suites should cover basic and extended regexes, anchors, word boundaries, character classes, captures, backreferences, `REG_NOSUB`, `REG_STARTEND`, no-match cases, and patterns large enough to force the large-state engine. Build signals include clean compilation of both generated matcher variants from `regexec.c`.
