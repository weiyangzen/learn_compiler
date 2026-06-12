# Research: sources/llvm-project/polly/lib/External/isl/isl_stream_private.h

## Purpose
This private header defines the internal token and stream structures used by isl parsers.

## Important APIs and Data Structures
`struct isl_token` stores token type, source location, keyword/newline flags, and a union payload for `isl_int`, string, `isl_map`, or `isl_pw_aff`. `struct isl_stream` stores the context, file/string source, line/column tracking, dynamic token buffer, character and token pushback arrays, keyword table, next dynamic token type, and YAML parser state/indent stacks. It declares `isl_token_new`.

## Control Flow
There is no implementation in the header. The field layout supports stream construction, tokenization, lookahead, error reporting, keyword lookup, and YAML nesting in `isl_stream.c`.

## Dependencies
It includes `isl_int.h`, `isl/stream.h`, and `isl_yaml.h`, which provide numeric storage, public stream types/token enums, and YAML state definitions.

## Integration Points
The header is consumed by stream implementation and parser code that needs token internals. It is the private contract behind the public `isl_stream` abstraction.

## Risks
The token union requires freeing based on `type`; adding token types must update cleanup and error reporting. The pushback arrays have fixed capacity and depend on assertions in implementation code. Direct access to `s->ctx` and parser state can couple parsers tightly to this representation.

## Test/Build Signals
Compile failures indicate mismatches between token/YAML enums and implementation. Parser tests covering token payloads and stream cleanup exercise these fields indirectly.
