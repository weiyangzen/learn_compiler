# Research: sources/yasm/modules/parsers/nasm/nasm-parser.h

Purpose: Defines NASM-family token types, scanner states, token access macros, expression helpers, and parser/lexer prototypes.

Important APIs/data structures: `enum tokentype` includes NASM directives, data/reserve directives, labels, `TIMES`, `DUP`, segment/WRT/ABS/REL modifiers, instruction/prefix/register tokens, operators, special IDs, local IDs, and `%line`. `enum nasm_parser_state` defines lexer states for directives, line changes, and instructions. The parser state itself is imported from `nasm-parser-struct.h`.

Control flow: This header is a shared contract for `nasm-parser.c`, `nasm-parse.c`, token generation, and the GAS Intel-syntax bridge. It determines how parse code inspects token payloads and constructs expressions with current line numbers.

Dependencies: Depends on `nasm-parser-struct.h` and libyasm expression, object, scanner, bytecode, and architecture types visible through included headers in consumers.

Integration points: Declares `nasm_parser_parse()`, `nasm_parser_cleanup()`, and `nasm_parser_lex()`. GAS Intel syntax can reuse NASM instruction parsing through compatible parser state and token contracts.

Risks: Token number/order changes must remain synchronized with generated tokenizers and parse branches. Macros hide ownership transfer, so new token payloads need explicit cleanup support in `destroy_curtok_()`.

Test/build signals: Compiling NASM/TASM parsers and running their regression scripts validates this interface indirectly.
