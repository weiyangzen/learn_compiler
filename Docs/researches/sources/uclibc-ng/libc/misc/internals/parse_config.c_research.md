# Research: sources/uclibc-ng/libc/misc/internals/parse_config.c

## Purpose
`parse_config.c` implements a small line-oriented configuration parser for libc builds, with a BusyBox-style standalone test path when `_LIBC` is not defined.

## Important APIs/Data Structures
- `parser_t *config_open(const char *filename)` opens a parser around a `FILE *`.
- `void config_close(parser_t *parser)` closes the file and frees parser-owned buffers.
- `int config_read(parser_t *parser, char ***tokens, unsigned flags, const char *delims)` reads and tokenizes one logical line.
- `bb_get_chunk_with_continuation` reads lines, handles backslash continuations, grows allocated buffers, or discards overlong fixed buffers.
- Flags include token count in low bits, minimum token count in the next byte, and behaviors such as `PARSE_TRIM`, `PARSE_COLLAPSE`, `PARSE_GREEDY`, `and PARSE_MIN_DIE`.
- The non-libc path can build a `parse_main` command around BusyBox helpers.

## Control Flow
In libc mode, `config_open` uses `fopen`, allocates a zeroed parser, and stores the stream. `config_read` lazily allocates one buffer containing token pointers and line storage, reads a continued logical line, trims leading delimiters, skips comments and empty lines, fills the token pointer array while replacing delimiters with NUL bytes, optionally collapses delimiter runs or greedily combines the final token, enforces minimum token counts, and returns the number of tokens. `config_close` releases the stream, dynamic data, and parser.

## Dependencies
- `internal/parse_config.h` for `parser_t` and flag definitions.
- stdio/string/allocation APIs: `fopen`, `fgets`, `fgetc`, `fclose`, `malloc`, `realloc`, `calloc`, `free`, `strspn`, `strcspn`, `strchrnul`, `and memset`.
- `PAGE_SIZE` for buffer growth.
- BusyBox `libbb` helpers only in the non-libc conditional path.

## Integration Points
- Used by libc-internal configuration readers that need simple token parsing without pulling larger parsers.
- Shares lineage and behavior with BusyBox parsing helpers.
- Builds as part of misc internals through `Makefile.in`.

## Risks
- `bb_get_chunk_with_continuation` mutates newline/backslash characters in place; off-by-one errors affect continuation semantics.
- Token pointer storage and line storage share one allocation, so `data_len` and `line_len` must remain consistent.
- On allocation or parse-minimum failures, the function returns 0 or retries rather than exposing detailed errno in all cases.
- The delimiter contract treats `delims[0]` as comment delimiter and `delims+1` as token delimiters; callers must pass compatible strings.
- The non-libc BusyBox path has a different API shape and should not be confused with libc mode.

## Test/Build Signals
- Tests should cover comments, blank lines, leading/trailing trim, delimiter collapse, empty tokens when collapse/trim are off, greedy final token, minimum-token retry, continuations, overlong lines, EOF, and NULL parser.
- Build should compile the `_LIBC` path in uClibc and not require BusyBox headers.
- Memory tests should verify parser buffers are freed by `config_close`.
