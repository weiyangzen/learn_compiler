# Research: sources/yasm/modules/parsers/gas/gas-parser.h

Purpose: Declares the GAS parser token model, parser state object, convenience access macros, and parser/lexer function contracts.

Important APIs/data structures: `enum tokentype` covers numeric, string, register, identifier, label, and line-marker tokens. `yystype` carries integer/float/string/bytecode/architecture token payloads. `enum gas_parser_state` controls scanner modes, and `yasm_parser_gas` stores object, preprocessor, linemap, scanner, current/peek token, local-label counters, directive HAMT, Intel-syntax flag, and preprocessor kind flags.

Control flow: The header does not execute code, but it defines the shared contract used by `gas-parser.c`, `gas-parse.c`, generated tokenizers, and Intel-syntax instruction parsing. Macros such as `curtok`, `ID_val`, and `p_expr_new_tree` shape most parser control-flow code.

Dependencies: Depends on libyasm types including `yasm_object`, `yasm_preproc`, `yasm_errwarns`, `yasm_linemap`, `yasm_scanner`, `HAMT`, bytecode, expression, and architecture data handles.

Integration points: `gas_parser_parse()`, `gas_parser_lex()`, `gas_parser_cleanup()`, and `parse_instr_intel()` are the key cross-file APIs. The parser state is the glue between scanner tokens, directive handling, section/symbol mutation, and architecture instruction parsing.

Risks: Many macros alias mutable fields, so token ownership and parser state transitions are implicit. Adding token variants requires synchronized updates in lexer destruction, `expect()` diagnostics, and parse branches.

Test/build signals: Every GAS parser and GAS-bin regression relies on this interface. Header compatibility is indirectly checked when the parser and generated scanner compile.
