# Research: sources/yasm/tools/re2c/token.h

## Purpose
`token.h` defines the token payload used for user action code inside re2c rules.

## Important APIs/Data Structures
- `Token` stores a `SubStr text` and source `line`.
- `Token_init()` copies the slice metadata and line into an existing token.
- `Token_new()` allocates and initializes a token.

## Control Flow
The scanner creates a `Token` when it finishes reading a braced action code block and stores it in `yylval.token`.

## Dependencies
It includes `substr.h` for `SubStr` definitions and allocation helpers.

## Integration Points
`scanner.c` produces `Token` values, `parser.c` attaches them to `RegExp_new_RuleOp()`, and `code.c` emits their text with source line directives.

## Risks
`Token_init()` shallow-copies the `SubStr`; the underlying scanner buffer must remain valid until code emission. Allocations are unchecked and tokens are not explicitly freed in the generation path.

## Test/Build Signals
Rules with multiline action blocks should verify token line preservation and output text fidelity in generated scanners.
