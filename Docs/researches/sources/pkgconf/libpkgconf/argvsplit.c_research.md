# Research: sources/pkgconf/libpkgconf/argvsplit.c

## Purpose
`argvsplit.c` implements shell-like splitting of a string into an argc/argv vector. It is used where pkgconf needs to parse flag strings into argument arrays.

## Important APIs and Data Structures
The public APIs are `pkgconf_argv_split(const char *src, int *argc, char ***argv)` and `pkgconf_argv_free(char **argv)`. The split function allocates one contiguous character buffer for all arguments and a separate pointer array. It tracks `quote`, `escaped`, `argc_count`, and `argv_size`.

## Control Flow
The splitter copies characters from `src` to the buffer while interpreting whitespace, single quotes, double quotes, and backslashes. Inside double quotes, POSIX-like escaping only treats `$`, backtick, `"`, and `\` as special after a backslash; otherwise the backslash is preserved. Whitespace terminates the current argument and advances the destination pointer. Unclosed quotes or trailing escapes cause failure and cleanup.

## Dependencies
The file depends on libpkgconf standard includes and public headers for types and character classification. It uses `calloc()`, `realloc()`, `free()`, `strlen()`, and `isspace()`.

## Integration Points
Callers receive an argv-style array and must free it with `pkgconf_argv_free()`, which expects `argv[0]` to point at the contiguous character buffer. The returned argument count excludes an empty trailing argument.

## Risks
The `realloc()` result for the pointer array is assigned directly to `*argv`; allocation failure would lose the old pointer and can lead to later null dereference or leak. Empty or all-whitespace input still sets `argv[0]` to the buffer but returns `argc` zero. The parser is shell-like but not a full shell parser, so command substitution, environment expansion, and many shell edge cases are intentionally unsupported.

## Test and Build Signals
Unit tests should cover simple words, repeated whitespace, single and double quotes, escaped spaces, backslashes inside double quotes, empty input, unclosed quotes, trailing backslashes, and long argument lists that force pointer-array growth.
