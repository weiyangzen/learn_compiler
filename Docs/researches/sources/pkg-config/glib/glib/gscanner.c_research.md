# Research: sources/pkg-config/glib/glib/gscanner.c

Source group: `group-007619-820d78f4108f`
Grouped report: `Docs/researches/groups/group-007619-820d78f4108f_research.md`

## `sources/pkg-config/glib/glib/gscanner.c`

Implements GLib’s configurable lexical scanner engine behind `GScanner`. The file covers scanner construction/destruction, symbol-table management, file/text input setup, tokenization, lookahead, error/warning reporting, and unexpected-token diagnostics. The core lexer path is `g_scanner_get_next_token()` / `g_scanner_peek_next_token()` -> `g_scanner_get_token_i()` -> `g_scanner_get_token_ll()`.

Important symbols and configuration:
- `g_scanner_config_template` defines the default language: whitespace skipping, identifier character sets, `#...<newline>` single-line comments, `/* ... */` multi-line comments, octal/hex/float support, quoted strings, symbol lookup, and token normalization such as `numbers_2_int`, `int_2_float`, `identifier_2_string`, `symbol_2_token`, `scope_0_fallback`, `store_int64`.
- `GScannerKey` plus `g_scanner_key_hash()`, `g_scanner_key_equal()`, and `g_scanner_lookup_internal()` implement scoped symbol lookup in a `GHashTable`; identifiers can be canonicalized through `to_lower()` when `case_sensitive` is false.
- Input handling is split between in-memory buffers and file descriptors via `g_scanner_input_text()`, `g_scanner_input_file()`, `g_scanner_peek_next_char()`, `g_scanner_get_char()`, and `g_scanner_sync_file_offset()`. File mode uses a fixed `READ_BUFFER_SIZE` readahead buffer and `read()`/`lseek()`.
- Diagnostics are centralized in `g_scanner_error()`, `g_scanner_warn()`, `g_scanner_msg_handler()`, and `g_scanner_unexp_token()`; the last one maps current/expected token state into human-readable parser messages.

Dependencies and integration role:
- Depends on GLib allocation/utilities (`g_new0`, `g_free`, `g_strdup_vprintf`, `g_strtod`, `g_ascii_strtoull`, `GString`, `GHashTable`, `GData`) plus low-level libc/POSIX I/O.
- This is reusable infrastructure rather than a language-specific parser: callers configure accepted lexical forms, feed text or a file descriptor, optionally register scoped symbols, and consume `GTokenType` plus `GTokenValue`.

Risks and behavior notes visible here:
- String handling is intentionally simple: single-quoted strings have no escape processing; double-quoted strings only support a small escape set plus octal escapes, not broader C escape syntax.
- Numeric scanning is permissive but subtle. `0b...` validation checks the first post-prefix character with base `10`, so rejection is only “not a digit”, while later conversion uses base `2`; malformed forms are surfaced through `endptr` and `G_ERR_*`.
- Lookahead is cached. After `g_scanner_peek_next_token()`, changing scope/configuration does not re-lex that token; this is explicitly called out and can surprise parser code.
- `g_scanner_input_file()` and sync logic assume seekable file descriptors for offset rewind; on non-seekable FDs `lseek()` fails and buffered state is retained.
- EOF/error state is sticky in `g_scanner_eof()` (`G_TOKEN_ERROR` is treated as EOF-like termination for callers).

Study notes:
- Read `g_scanner_get_token_ll()` as the actual lexer grammar; everything else is API/state management.
- The post-processing layer in `g_scanner_get_token_i()` is important because returned token classes may differ from low-level lexed classes due to config flags.
- Symbol resolution happens after identifier lexing, so “keywords” are implemented by populating the scanner symbol table rather than hardcoding them in the lexer.
