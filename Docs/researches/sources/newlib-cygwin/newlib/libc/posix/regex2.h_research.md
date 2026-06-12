# Research: sources/newlib-cygwin/newlib/libc/posix/regex2.h

## Purpose
`regex2.h` defines the internal opcode, character-set, and compiled-regex structures shared by the Henry Spencer regex compiler, executor, and freer.

## Important APIs/data structures
The header defines strip operation encoding using `sop`, `sopno`, `OP`, `OPND`, and opcodes such as `OEND`, `OCHAR`, `OBOL`, `OEOL`, `OANY`, `OANYOF`, `OBACK_`, `O_BACK`, `OPLUS_`, `O_PLUS`, and related assertion/backreference markers. It defines `cset`, character-set bit operations such as `CHadd`, `CHsub`, and `CHIN`, category type `cat_t`, and `struct re_guts` containing compiled strip storage, character sets, flags, anchor counts, categories, required literal optimization data, jump tables, subexpression count, backreference flag, and plus nesting depth.

## Control flow
There is no runtime control flow. Preprocessor macros encode and decode regex strip operations and manipulate character-set bit vectors.

## Dependencies
The header assumes inclusion after standard regex and limits types are available from the including source. It is private to `regcomp.c`, `regexec.c`, and `regfree.c` and relies on matching definitions in `utils.h` and `<regex.h>`.

## Integration points
`regcomp.c` allocates and fills `struct re_guts`, `regexec.c` reads it to execute matches, `engine.c` interprets its strip opcodes, and `regfree.c` frees its allocated members. The magic constants `MAGIC2` and opcode layout are internal ABI across these files.

## Risks
Changing opcode numeric encodings, structure layout, or ownership fields requires coordinated changes in compiler, executor, and freer. Character-set macros are explicitly unsafe in some contexts and assume valid unsigned character inputs. Jump table pointers may be biased and must be freed exactly as `regfree.c` expects.

## Test/build signals
Build signals include clean compilation of all regex sources using this header. Behavioral tests should compile, execute, and free patterns exercising every opcode class, including anchors, repeats, branches, character sets, categories, backreferences, and required-literal optimizations.
