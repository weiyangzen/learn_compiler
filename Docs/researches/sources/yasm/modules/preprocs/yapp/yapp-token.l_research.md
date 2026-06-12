# Research: sources/yasm/modules/preprocs/yapp/yapp-token.l

## Purpose
Flex lexer for the YAPP preprocessor, turning NASM-like preprocessor text into parser tokens while tracking includes and source locations.

## Important APIs/Data Structures
Exports `yapp_lex_initialize(FILE *f)`, `set_inhibit()`, `yapp_preproc_current_file`, `yapp_preproc_line_number`, flex start states `incl`, `line`, and `inhibit`, and token value writes through `yapp_preproc_lval`.

## Control Flow
Flex rules execute by longest-match and start-condition priority, returning parser tokens or updating lexer state for includes, line directives, inhibited blocks, comments, whitespace, and punctuation.

## Dependencies
Depends on flex, generated scanner conventions, libyasm allocation/diagnostic helpers, and YAPP parser token definitions.

## Integration Points
Integrated as the lexical front end for the YAPP preprocessor parser.

## Risks
Lexer memory ownership, simplistic include/string parsing, and start-condition recovery are the main risks.

## Test/Build Signals
Scanner generation, parser build success, and preprocessor-heavy assembly tests are the useful signals.
