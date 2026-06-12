# Research: sources/sparse/token.h

## Purpose
Defines Sparse's lexical token model, input stream metadata, interned identifiers, token type enums, special punctuator values, token payloads, and tokenizer public functions.

## Important APIs/Data Structures
Important structures are `struct stream`, `struct ident`, `struct string`, `struct argcount`, and `struct token`. Public objects/functions include `input_streams`, `input_stream_nr`, `hash_stream()`, `init_stream()`, `stream_prev()`, `stream_name()`, `show_token()`, `quote_token()`, `hash_ident()`, `built_in_ident()`, `built_in_token()`, `tokenize()`, and `tokenize_buffer()`.

## Control Flow
Tokenizer code fills `struct token` chains with position data and type-specific union payloads; parser and preprocessor code walk the linked stream until the self-referential EOF token.

## Dependencies
Includes `<sys/types.h>` and `lib.h`; it refers to `struct position`, `struct symbol`, allocation helpers, and list/macros defined elsewhere.

## Integration Points
Every preprocessing/parsing path depends on these definitions, and validation test drivers use token display helpers when emitting diagnostics or preprocessed output.

## Risks
The token structure is intentionally compact and stored in long-lived memory; adding fields has memory impact. Embedded char token variants and special token numeric ordering are coupled to tokenizer arithmetic.

## Test/Build Signals
Build coverage, lexer/preprocessor validation, token display tests, and clients such as `test-lexing` exercise this header.
