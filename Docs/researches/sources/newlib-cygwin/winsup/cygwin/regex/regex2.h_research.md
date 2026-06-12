# Research: sources/newlib-cygwin/winsup/cygwin/regex/regex2.h

## Purpose

`regex/regex2.h` defines the private data model shared by the regex compiler, executor, and freer. It describes compiled regex strips, character sets, magic values, and the `re_guts` structure hidden behind public `regex_t`.

## Important APIs/Data Structures

Important definitions include `MAGIC1`, `MAGIC2`, `sop`, `sopno`, `OP`, `OPND`, `SOP`, and strip opcodes such as `OCHAR`, `OANYOF`, `OPLUS_`, `O_PLUS`, `OCH_`, `OOR1`, `OOR2`, `O_CH`, `OBOW`, `OEOW`, `OBOS`, and `OEOS`.

Character sets use `cset`, which stores a bitmap for low characters plus arrays of wide characters, ranges, and character classes. Helpers `CHIN1` and `CHIN` test membership with invert and case-folding support.

`struct re_guts` stores the compiled strip, csets, compile flags, state counts, anchor counts, must-match substring and Boyer-Moore tables, subexpression count, backreference flag, and plus nesting depth.

## Control Flow

This header contains inline membership logic but no top-level algorithm. `regcomp.c` fills `re_guts`, emits strip operators, and allocates csets. `engine.c` reads those operators and calls `CHIN` during matching. `regfree.c` releases allocations described by `re_guts`.

## Dependencies

The header depends on wide-character types and functions (`wint_t`, `wctype_t`, `towlower`, `towupper`, `iswctype`, `iswalnum`), character bounds (`CHAR_MIN`, `CHAR_MAX`), `assert`, and `NC`/`NC_MAX`/`uch` definitions from `utils.h`.

## Integration Points

This is the ABI-like private contract among the listed regex files. Any change to strip encoding, `cset`, or `re_guts` must be reflected in the compiler, executor, error paths, and freer together.

## Risks

Strip operators pack opcode and operand into an unsigned long using fixed masks, so operand size and offset calculations must stay within `OPDMASK`. `CHIN` behavior depends on locale, multibyte mode, invert flags, and case folding. `ISWORD` casts through `uch`, which is suitable for this implementation's word-boundary checks but can be subtle for wide characters.

## Test/Build Signals

Build signals are strong because all regex C files include this header and will fail quickly if structure fields drift. Runtime tests should indirectly cover each opcode class, cset inversion, wide ranges, character classes, case-insensitive sets, word boundaries, and very large compiled strips.
