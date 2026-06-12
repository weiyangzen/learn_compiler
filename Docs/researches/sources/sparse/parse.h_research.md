# Research: sources/sparse/parse.h

## Purpose
`parse.h` defines the parser's statement AST shape and exposes parser entry points used by the rest of Sparse.

## Important APIs/Data Structures
- `enum statement_type` covers declarations, expressions, compounds, control flow, labels/gotos, asm, context, and range statements.
- `struct statement` is a tagged union with fields for each statement kind, including nested statement lists, expressions, labels, switch/case symbols, iterator break/continue symbols, asm operands, and range bounds.
- Exports computed-goto globals: `function_computed_target_list` and `function_computed_goto_list`.
- Declares parser APIs for expressions, labels, display helpers, external declarations, integer type selection, inlining, parser initialization, and token expectation.

## Control Flow
The header has no runtime control flow. Its union layout determines how parser and later passes interpret statement nodes based on `type`.

## Dependencies
Includes `symbol.h`, which supplies symbol/list declarations and supporting types referenced by statement fields.

## Integration Points
- `parse.c` fills `struct statement` trees.
- Linearization and analysis passes consume these trees through the fields defined here.
- Expression parsing and symbol checking integrate through declared APIs such as `parse_expression()` and `external_declaration()`.

## Risks
- The anonymous union makes field misuse easy if statement `type` is not checked first.
- Adding a statement kind requires updating parser construction, display helpers, and downstream consumers.
- Several fields point into symbol and expression lists managed by other allocators; lifetime assumptions must match parser arena behavior.

## Test/Build Signals
- Build failures will expose missing enum cases only where switches are exhaustive.
- Behavioral tests should parse representative control-flow, asm, label, and initializer constructs and verify later passes consume the expected statement fields.
