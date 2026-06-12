# Research: sources/llvm-project/mlir/lib/AsmParser/AffineParser.cpp

## Purpose

`AffineParser.cpp` implements parsing for MLIR affine maps, affine expressions, and integer sets. It supports inline textual forms with named dimension/symbol identifiers and operation-parser forms with SSA identifiers. It also exposes top-level string parsing helpers for affine maps and integer sets.

The parser enforces affine-expression restrictions while building `AffineExpr`, `AffineMap`, and `IntegerSet` IR objects.

## Important APIs/data structures

- Internal `AffineParser : Parser` carries affine-specific state: `allowParsingSSAIds`, `parseElement`, operand counts, and the `dimsAndSymbols` name-to-expression table.
- `AffineLowPrecOp` covers `+` and `-`; `AffineHighPrecOp` covers `*`, `floordiv`, `ceildiv`, and `mod`.
- `parseAffineExpr()`, `parseAffineLowPrecOpExpr()`, `parseAffineHighPrecOpExpr()`, and `parseAffineOperandExpr()` implement expression parsing and precedence.
- `parseDimIdList()`, `parseSymbolIdList()`, and `parseDimAndOptionalSymbolIdList()` parse map/set binders.
- `parseAffineMapOrIntegerSetInline()`, `parseAffineMapRange()`, and `parseIntegerSetConstraints()` build affine maps or integer sets.
- `parseAffineMapOfSSAIds()` and `parseAffineExprOfSSAIds()` support operation assembly parsing with a callback for SSA value uses.
- Public wrappers on `Parser` and free functions `mlir::parseAffineMap()` / `mlir::parseIntegerSet()` expose the implementation.

## Control Flow

Expression parsing uses two precedence levels plus unary negation and parentheses. Low-precedence parsing handles `+` and `-`, and when it sees a high-precedence operator it delegates to high-precedence parsing for the right-associated chain. All binary affine operators are treated as left associative.

`getAffineBinaryOpExpr()` validates affine legality. Multiplication requires at least one operand to be symbolic or constant. `floordiv`, `ceildiv`, and `mod` require the right operand to be symbolic or constant. Invalid forms emit diagnostics at the operator location and return null.

Identifier parsing either looks up a bare identifier in the declared dimension/symbol table or parses SSA ids when allowed. New SSA ids are handed to the `parseElement` callback, assigned the next affine dim or symbol expression, and remembered so repeated uses map to the same expression. `symbol(%x)` forces SSA parsing as a symbol.

Map/set inline parsing first parses dimension and optional symbol binders. A following `->` selects affine-map range parsing; a following `:` selects integer-set constraint parsing. Constraints normalize `lhs >= rhs` to `lhs - rhs >= 0`, `lhs <= rhs` to `rhs - lhs >= 0`, and equality to `lhs - rhs == 0`.

Top-level string parsing creates a temporary source manager, parser state, diagnostic handler, and parser, then requires EOF after the affine map or integer set.

## Dependencies

- Local parser infrastructure comes from `Parser.h` and `ParserState.h`.
- MLIR IR classes supply `AffineExpr`, `AffineMap`, `IntegerSet`, diagnostics, contexts, and operation assembly parser delimiters.
- LLVM source manager, memory buffer, error handling, and raw streams support standalone string parsing and diagnostics.

## Integration Points

- Core MLIR assembly parsing calls the `Parser::parseAffine*Reference` methods for textual affine attributes and references.
- Operation parsers use `parseAffineMapOfSSAIds()` and `parseAffineExprOfSSAIds()` with a callback that parses SSA value operands and receives whether an operand is a symbol.
- Public `mlir::parseAffineMap()` and `mlir::parseIntegerSet()` let tests and tools parse standalone strings outside full module parsing.
- Diagnostic behavior integrates with MLIR source locations and `SourceMgrDiagnosticHandler`.

## Risks

- The parser is handwritten recursive descent; precedence and left-associativity depend on careful delegation between low- and high-precedence functions.
- Error comments note that high-precedence operator locations are not always fully accurate.
- The code accepts keyword-like tokens as bare identifiers in some contexts, so grammar changes can affect identifier parsing.
- SSA id state is keyed by token spelling; the callback and `dimsAndSymbols` ordering must stay consistent with parsed operands.
- Region-branch-style TODOs are not here, but standalone parse helpers assert if the input kind is not the expected map/set after parsing.
- Some documented grammar comments mention positive integer restrictions for div/mod, while the implementation checks symbolic-or-constant operands; semantic validation may also occur in affine expression construction.

## Test/build signals

- Parser tests should cover affine precedence, left associativity, unary negation, parentheses, bare dimensions/symbols, SSA dimensions, `symbol(%x)`, duplicate identifier diagnostics, undeclared identifiers, and malformed binary operands.
- Integer-set tests should cover `>=`, `<=`, `==`, empty constraint lists, and map-vs-set reference diagnostics.
- Standalone string parsing should verify EOF enforcement and expected assertions for map/set mismatches in debug configurations.
- Build coverage comes from MLIR AsmParser and all dialect assembly tests that use affine maps or integer sets.
