# Research: sources/sparse/lib.c

## Purpose
`lib.c` provides sparse library entry points, diagnostics, preprocessing buffers, built-in stream setup, command-line initialization, parsing of files/token streams, and wrapper APIs for clients.

## Important APIs/Data Structures
- Public diagnostics: `info()`, `warning()`, `sparse_error()`, `expression_error()`, `error_die()`, and `die()`.
- Public preprocessing/parser APIs: `add_pre_buffer()`, `sparse_initialize()`, `sparse_keep_tokens()`, `__sparse()`, `sparse()`, and `report_stats()` declaration from header.
- File-local state includes `show_info`, `pre_buffer_begin`, and `pre_buffer_next`.
- Uses `struct position`, token streams, symbol lists, string lists, and sparse global option/error state.

## Control Flow
Diagnostics format source locations, include chains, and messages, then update `has_error` for errors. Initialization parses options, creates builtin/predefined macro streams, initializes symbols/parsers/target state, and returns initial symbols plus file list. `sparse_file()` tokenizes/preprocesses a file, `sparse_tokenstream()` parses external declarations until end-of-stream, and wrappers choose whether to keep or free tokens.

## Dependencies
This file relies on tokenization, preprocessing, symbol tables, parsing, target/options setup, stream naming, and allocator/stat facilities defined elsewhere in sparse. It uses standard formatting and varargs libraries.

## Integration Points
Client programs such as `graph.c` and `obfuscate.c` call `sparse_initialize()` and `sparse()`/`__sparse()` to obtain symbols. Parser/evaluator code uses diagnostics and pre-buffer insertion. Builtin setup influences expression parsing, expansion, and linearization.

## Risks
Diagnostics must avoid misleading include chains and must preserve `has_error` phase bits. Initialization order is fragile because keywords, target types, builtin macros, and parser state depend on each other. Token-retention wrappers must not free tokens needed by callers.

## Test/Build Signals
Signals include command-line option tests, preprocessing tests, diagnostics with include chains, parsing multiple files, token-keeping clients, and clean behavior after parse errors. Build must link all sparse library users against this file.
