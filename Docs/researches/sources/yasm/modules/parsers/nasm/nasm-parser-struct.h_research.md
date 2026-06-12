# Research: sources/yasm/modules/parsers/nasm/nasm-parser-struct.h

Purpose: Separates NASM parser semantic-value and parser-state definitions so other parser headers and bridge code can reference them without circular dependencies.

Important APIs/data structures: `nasm_yystype` carries token payloads: integer info, strings, integer/float numbers, bytecode, architecture data, and length-bearing strings. `yasm_parser_nasm` stores dialect flags, object, local-label base, preprocessor, errwarns, linemap, previous bytecode, scanner, current and peek tokens, and absolute-section expressions.

Control flow: The struct is filled by `nasm_do_parse()`, mutated by `nasm_parser_parse()`, and consulted by all NASM/TASM parse helpers. Absolute-section fields control whether bytecode is appended or converted into location-counter expressions.

Dependencies: Uses libyasm types for object, preprocessor, errwarns, linemap, bytecode, scanner, and expressions.

Integration points: Shared by NASM parser implementation and GAS Intel-syntax instruction parsing, allowing the same instruction parser machinery to operate on a supplied scanner buffer.

Risks: The struct owns memory for `locallabel_base` and expression pointers, while token payload ownership is transient. Any new state must be initialized in `nasm_do_parse()` and cleaned consistently.

Test/build signals: NASM/TASM parser compilation is the build signal; absolute-section and local-label tests (`newsect.asm`, `struc*.asm`, `locallabel*.asm`) are behavioral signals.
