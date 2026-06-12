# Research: sources/sparse/tokenize.c

## Purpose
Implements Sparse's low-level C tokenizer: stream registration, character normalization, pp-number/string/comment/special/identifier tokenization, identifier interning, token display, and buffer/file tokenization entry points.

## Important APIs/Data Structures
Exports `stream_name()`, `stream_prev()`, `show_special()`, `show_ident()`, `show_string()`, `show_token()`, `quote_token()`, `hash_stream()`, `init_stream()`, `show_identifier_stats()`, `hash_ident()`, `built_in_ident()`, `built_in_token()`, `tokenize_buffer()`, and `tokenize()`. Key internals include `stream_t`, `nextchar_slow()`, `nextchar()`, `get_one_number()`, `eat_string()`, `get_one_special()`, `get_one_identifier()`, and `tokenize_stream()`.

## Control Flow
`tokenize()` registers an input stream, initializes a lightweight scanner, emits a `TOKEN_STREAMBEGIN`, repeatedly skips whitespace or allocates a token and dispatches by character class, then appends `TOKEN_STREAMEND` and the global EOF token. `nextchar_slow()` handles CR/LF normalization, tabs, line splicing, EOF diagnostics, and file reads; fast-path `nextchar()` handles ordinary bytes.

## Dependencies
Uses libc I/O/string/ctype/read support plus Sparse allocation, diagnostics, position, token, symbol, and utility facilities from `lib.h`, `allocate.h`, `token.h`, and `symbol.h`.

## Integration Points
This is the first stage for preprocessing and parsing. `test-lexing`, `sparse_initialize()`, `sparse()`, macro expansion, diagnostic positioning, and identifier symbol lookup depend on the token chains and interned identifiers created here.

## Risks
Static display buffers are not reentrant; identifier length is stored in an unsigned char; long identifiers are truncated by the 256-byte local buffer; pp-number and string limits intentionally recover with warnings. Token special-value ordering is coupled to `token.h` enums and `COMBINATION_STRINGS`.

## Test/Build Signals
Lexer/preprocessor validation, tests around comments, strings, escaped newlines, no-newline EOF, wide string/char handling, and identifier statistics are the main signals.
