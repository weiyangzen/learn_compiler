# Research: sources/llvm-project/polly/lib/External/isl/isl_stream.c

## Purpose
This file implements isl's lexical input stream and a small YAML-state reader. It tokenizes strings or files into isl parser tokens, manages keyword registration, provides token lookahead/pushback, reports syntax errors, and supports flow/block YAML mappings and sequences.

## Important APIs and Data Structures
Important structures are `struct isl_keyword`, `struct isl_token`, and `struct isl_stream`. Public functions include stream constructors, keyword registration, token creation/access/free, token reading (`isl_stream_next_token`, `isl_stream_next_token_on_same_line`), token predicates/eating, identifier reading, stream cleanup, and YAML helpers (`isl_stream_yaml_next`, start/end mapping, start/end sequence). Tokens can hold integers, strings, maps, or piecewise affine expressions.

## Control Flow
`isl_stream_new_file` and `isl_stream_new_str` allocate a stream over a file or string. Character reading tracks line/column positions, supports limited unget buffers, and skips backslash-newline continuations. `next_token` handles whitespace/comments, punctuation, numeric values, identifiers/keywords, strings, multi-character operators, and unknown tokens. YAML functions maintain a stack of states and indentation values and advance based on flow delimiters, block indentation, colons, commas, and dashes.

## Dependencies
The file includes C library character/string utilities and isl internals: `isl_ctx_private.h`, `isl_stream_private.h`, `isl/map.h`, `isl/aff.h`, `isl_val_private.h`, and `isl_options_private.h`. It depends on `isl_hash_table` for dynamic keywords and on `isl_printer` to display map/aff tokens in error messages.

## Integration Points
All isl textual parsers use this stream layer to consume tokens. Generated read templates and type-specific parsers rely on token pushback, `eat` helpers, identifier parsing, and syntax diagnostics. YAML support integrates with isl readers that accept YAML-like serialized forms.

## Risks
The stream has fixed-depth token and character pushback buffers of five entries. Token ownership is manual; pushed tokens are freed at stream destruction, and unexpected remaining tokens trigger an error. Lexing has many multi-character operator branches where pushback correctness affects later parsing. YAML indentation logic is sensitive to token column values.

## Test/Build Signals
Build success requires all token types and YAML states to match the public/private stream headers. Behavioral signals include parser tests for sets/maps/affs, comments, line continuations, keywords, string literals, syntax errors, and YAML flow/block inputs.
