# Research: sources/yasm/tools/re2c/parse.h

## Purpose
`parse.h` declares the parser-level symbol table for named regular expressions and the top-level parse interface.

## Important APIs/Data Structures
- `Symbol` links a copied `Str name` to a `RegExp *re` definition.
- `Symbol_init()`, `Symbol_new()`, and `Symbol_find()` create or look up named regexes.
- `line_source()` emits source line directives.
- `parse(FILE *, FILE *)` processes an input file into generated output.

## Control Flow
Inline `Symbol_new()` allocates a `Symbol` and delegates initialization. The parser implementation uses this symbol table when it sees `ID = expr;` definitions or ID references.

## Dependencies
It includes `scanner.h` and `re.h`, tying together tokenization, string slices, and regex tree definitions.

## Integration Points
`parser.c` calls `Symbol_find()` and `parse()`, while `actions.c` implements the symbol functions. `main.c` calls `parse()` after stream setup.

## Risks
The symbol table is process-global in `actions.c`, so symbols persist across `/*!re2c` blocks and are not freed. Duplicate definitions are detected only when assigning `sym->re` in the parser.

## Test/Build Signals
Inputs with named regex definitions, redefinitions, and undefined references should validate this layer. Multi-block inputs should check whether symbol persistence is intended.
