# Research: sources/llvm-project/mlir/lib/AsmParser/LocationParser.cpp

## Purpose
`LocationParser.cpp` implements parsing of MLIR location attributes used inside `loc(...)` syntax and attribute values. It supports file/line/column ranges, named locations, callsite locations, fused locations with optional metadata, unknown locations, and location aliases through extended attributes.

## Important APIs/data structures
- `Parser::parseLocationInstance` dispatches all location forms.
- `parseCallSiteLocation` parses `callsite(callee at caller)`.
- `parseFusedLocation` parses `fused<metadata>?[loc, ...]`.
- `parseNameOrFileLineColRange` handles string-starting locations, including `NameLoc`, `FileLineColLoc`, and `FileLineColRange`.
- Output is always a `LocationAttr &`, with concrete values such as `CallSiteLoc`, `FusedLoc`, `NameLoc`, `FileLineColLoc`, `FileLineColRange`, and `UnknownLoc`.

## Control Flow
The parser first accepts a `#` extended attribute and checks that it is a `LocationAttr`. String tokens are interpreted as names unless followed by `:`, in which case line/column/range parsing is performed. Bare identifiers dispatch to `callsite`, `fused`, or `unknown`; anything else emits a wrong-token diagnostic. Recursive calls parse nested locations for callsite, fused members, and child named locations.

## Dependencies
The file depends on `Parser.h`, `Token.h`, builtin attributes, and MLIR location classes. It also uses optional unsigned integers from token parsing to validate line and column numbers.

## Integration Points
`AttributeParser.cpp` uses this for `loc(...)` attributes. `Parser.cpp` uses it for trailing operation and block-argument locations, including alias-aware wrappers. `DialectSymbolParser.cpp` can provide location aliases as extended attributes. Parsed locations become IR locations or source-mapping metadata.

## Risks
The grammar overloads string tokens as both names and file paths, so the presence of `:` controls interpretation. Range syntax permits `to line:column` and `to :column`, and mistakes there need clear diagnostics. Extended attributes must actually be `LocationAttr`; otherwise the parser emits an error after dialect/alias parsing has already run.

## Test/build signals
Signals include parser tests for name, child-name, file-line-col, file-line-col-range, callsite, fused metadata, unknown, alias locations, malformed range syntax, and wrong attribute type through `#alias`.
