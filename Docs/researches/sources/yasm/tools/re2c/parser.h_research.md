# Research: sources/yasm/tools/re2c/parser.h

## Purpose
`parser.h` defines token constants and semantic value storage shared by the generated scanner and recursive-descent parser.

## Important APIs/Data Structures
- Token enum values include `CLOSESIZE`, `CLOSE`, `ID`, `CODE`, `RANGE`, `STRING`, and `NONE`.
- Macros map token names to numeric values for compatibility.
- `yystype` union carries `Symbol *`, `RegExp *`, `Token *`, `char op`, and `ExtOp` values.
- `extern yystype yylval` is the scanner-to-parser value channel.

## Control Flow
There is no runtime control flow; `scanner.c` fills `yylval`, and `parser.c` consumes it according to the current token.

## Dependencies
It includes `parse.h` so the union can reference `Symbol`, `RegExp`, `Token`, and `ExtOp` definitions.

## Integration Points
This header is included by both scanner implementations and `parser.c`, forming the ABI between tokenization and parsing.

## Risks
Token numeric assignments are fixed and must match generated scanner expectations. Since `yylval` is global, the parser is not reentrant or thread-safe.

## Test/Build Signals
Successful compilation of `scanner.c` and `parser.c` validates token/value agreement. Runtime parse tests should exercise every semantic union member.
