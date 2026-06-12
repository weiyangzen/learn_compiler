# Research: sources/yasm/modules/preprocs/yapp/yapp-preproc.h

## Purpose
Declares shared YAPP preprocessor token, parser-state, output-state, lexer, and linemap interfaces.

## Important APIs/Data Structures
`YAPP_Token` stores token type, original string, and numeric/string value union. `YAPP_State` enumerates parser states such as initial, assign, macro definition, need-EOL, and EOF. `YAPP_Output` tracks conditional output states. Declares `yapp_lex_initialize`, `set_inhibit`, `yapp_preproc_linemap`, and `cur_lindex`.

## Control Flow
The header defines state names consumed by `yapp-preproc.c`; runtime transitions occur in `yapp_preproc_input`.

## Dependencies
Requires `FILE` and Yasm linemap declarations from including contexts. The lexer generated from `yapp-token.l` must provide the declared functions.

## Integration Points
Included by `yapp-preproc.c` and expected to match token definitions in `yapp-token.h`. The `cur_lindex` macro connects YAPP diagnostics to Yasm's current linemap index.

## Risks
Some states are declared but not fully used in current `yapp-preproc.c`, which can mislead maintainers about implemented features. Token value ownership is not documented in the type.

## Test/Build Signals
Compilation of YAPP and lexer output validates declaration consistency. YAPP tests exercise the output-state enum through conditionals.
