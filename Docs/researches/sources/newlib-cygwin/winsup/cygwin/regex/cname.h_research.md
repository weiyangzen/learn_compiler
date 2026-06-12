# Research: sources/newlib-cygwin/winsup/cygwin/regex/cname.h

## Purpose

`regex/cname.h` supplies the character-name lookup table used by the regex compiler for bracket collating-symbol syntax such as `[.newline.]` or `[.hyphen-minus.]`. It maps POSIX character names to single-byte character codes.

## Important APIs/Data Structures

The file defines one static table:

```c
static struct cname {
  const char *name;
  char code;
} cnames[];
```

Entries include control-character abbreviations, descriptive aliases, punctuation names, digits, letters, and common POSIX names for whitespace and symbols.

## Control Flow

This header has no functions. Its control flow is provided by consumers, primarily the regex parser, which scans `cnames` to convert a named collating element into a `char` code. The table must be included in a C translation unit that wants a private static copy.

## Dependencies

The table depends only on C string and character constants. Semantically it depends on the regex compiler's parser for bracket expressions and on the execution character set matching the intended POSIX names for single-byte characters.

## Integration Points

`regcomp.c` uses this table while parsing bracket terms and collating elements. It integrates POSIX regex source syntax with the internal `wint_t`/`cset` representation described in `regex2.h`.

## Risks

The `code` field is `char`, so this table only represents single-byte named characters. Locale-specific multi-character collating elements are not represented here. Duplicate aliases intentionally map to the same code, so lookup order must tolerate synonyms.

## Test/Build Signals

Useful tests compile patterns with named collating elements for controls, whitespace, punctuation, digits, and aliases, then verify matching behavior. Build coverage should ensure the including file sees only one intended static definition and no conflicting `struct cname` definition.
