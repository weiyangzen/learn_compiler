# Research: sources/newlib-cygwin/newlib/libc/posix/cclass.h

## Purpose
`cclass.h` defines the named POSIX character classes recognized by the Henry Spencer regex compiler in bracket expressions.

## Important APIs/data structures
The header defines `citype`, an enum containing `CALNUM`, `CALPHA`, `CBLANK`, `CCNTRL`, `CDIGIT`, `CGRAPH`, `CLOWER`, `CPRINT`, `CPUNCT`, `CSPACE`, `CUPPER`, and `CXDIGIT`. It also defines a static `cclasses[]` table mapping class names such as `"alpha"` and `"digit"` to those enum values.

## Control flow
There is no runtime control flow in the header. `regcomp.c` includes it and searches the table when parsing bracket character classes such as `[[:alpha:]]`.

## Dependencies
The file is a private regex compiler header and assumes `NULL` is available from prior includes in the including source. It has no include guard because it is intended for controlled inclusion in `regcomp.c`.

## Integration points
`regcomp.c` uses this table in `p_b_cclass` to translate textual class names into ctype-based character set construction. It works alongside `cname.h` for named collating symbols.

## Risks
The table must remain NUL-terminated. Adding or renaming entries without updating parser switch logic in `regcomp.c` can produce unrecognized or incorrectly populated classes. Locale and multibyte behavior is limited by the surrounding regex implementation.

## Test/build signals
Regex tests should compile bracket expressions for every listed class and reject unknown class names. Build signals include successful inclusion by `regcomp.c` without duplicate static symbol conflicts.
