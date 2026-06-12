# Research: sources/llvm-project/mlir/test/lib/Dialect/Test/TestOpsSyntax.cpp

## Purpose

This C++ file implements custom parser/printer and type-inference hooks for the syntax-focused subset of the MLIR `test` dialect. It backs operations declared in `TestOpsSyntax.td`, registers those syntax operations with `TestDialect`, and provides reusable custom directive functions consumed by declarative assembly formats.

## Important APIs/Data Structures

- `OpAsmParser`, `OpAsmPrinter`, and `OperationState` drive all custom parse/print logic.
- `OpAsmParser::UnresolvedOperand`, `SmallVectorImpl`, `Type`, `TypeRange`, `Region`, `Block`, `SuccessorRange`, `NamedAttrList`, `IntegerAttr`, `StringAttr`, and `DictionaryAttr` appear in custom directive signatures generated from TableGen format directives.
- `ParseIntegerLiteralOp`, `ParseWrappedKeywordOp`, and `ParseB64BytesOp` define full custom parsers/printers.
- `WrappingRegionOp`, `PrettyPrintedRegionOp`, and `PolyForOp` define custom region-oriented assembly.
- `FormatInferType2Op::inferReturnTypes` supplies the implementation for an operation that declared `InferTypeOpInterface` methods in TableGen.
- `TestReturnOp::create` is used to synthesize terminators in generated regions.
- `llvm::encodeBase64` and `parser.parseBase64Bytes` implement the base64 parser/printer test.

## Control Flow

Custom directive helpers at the top parse and print individual assembly fragments:

- Operand directives parse required, optional, and variadic operands, then print them as `operand[, opt] -> (variadic...)`.
- Result/type directives parse and print type lists after `:` and `->`.
- Region directives parse one required region and at most one extra region; the printer prints all variadic regions after a comma.
- Successor directives parse one required successor and one optional successor, then intentionally duplicate the optional successor into the variadic list.
- Attribute, spacing, attr-dict, and optional-operand-reference directives exercise smaller generated-format behaviors.

The standalone operation parsers then layer on these APIs:

- `ParseIntegerLiteralOp::parse` treats an absent colon as zero results; otherwise it parses a count and appends that many index results.
- `ParseWrappedKeywordOp` stores a parsed keyword as a string attribute.
- `ParseB64BytesOp` decodes base64 text into a string attribute, and printing re-encodes it.
- `WrappingRegionOp::parse` expects `wraps`, parses one generic operation into a new region, appends a `test.return`, forwards wrapped result types to the wrapper, and adopts the wrapped operation location.
- `PrettyPrintedRegionOp::parse` parses operands first, then either falls back to generic operation parsing or consumes the compact `start <op-name> end : <function-type>` spelling and constructs an inner operation plus return.
- `PolyForOp::parse` parses an undelimited list of region arguments, assigns index type to each, and parses the body region with those arguments.
- `parseOptionalLoc` captures either an explicit location specifier or the current source location, and `printOptionalLoc` prints it back as a location specifier.
- `parseCustomOperationNameEntry` exercises `parseCustomOperationName` and stores the name as a string attribute.

At the end, `GET_OP_CLASSES` includes generated operation method bodies and `TestDialect::registerOpsSyntax()` adds the generated op list to the dialect.

## Dependencies

- Local headers: `TestOpsSyntax.h`, `TestDialect.h`, and `TestOps.h`.
- MLIR parser/printer support from `mlir/IR/OpImplementation.h`.
- LLVM base64 support from `llvm/Support/Base64.h`.
- Generated include: `TestOpsSyntax.cpp.inc`.
- The implementation assumes operation declarations and custom directives generated from `TestOpsSyntax.td`, plus `TestReturnOp` from the broader test operation set.

## Integration Points

- Provides the C++ functions that TableGen-generated declarative assembly formats call for `custom<...>` directives.
- Implements custom assembly for operations that set `hasCustomAssemblyFormat = 1` in `TestOpsSyntax.td`.
- Registers syntax operations through `TestDialect::registerOpsSyntax()`, making them available to parsing, printing, and lit tests.
- Bridges syntax-only operations with the broader test dialect by creating `TestReturnOp` terminators and including `TestOps.h`.
- Tests generic operation parsing APIs by calling `parseGenericOperation`, `parseGenericOperationAfterOpName`, and `parseCustomOperationName`.

## Risks

- Custom directive function names and signatures must exactly match generated expectations from `TestOpsSyntax.td`; changing either side can break compilation.
- `ParseB64BytesOp::parse` builds a `StringRef` from `bytes.front()`, so empty decoded byte vectors would be unsafe unless `parseBase64Bytes` guarantees non-empty input in tested cases.
- `WrappingRegionOp::print` assumes the wrapped operation is the first operation in the first block.
- `PrettyPrintedRegionOp::print` assumes the region has a single non-terminator inner operation before the terminator and special-cases only `test.special.op`.
- The successor custom directive duplicates a parsed successor into the variadic successor list; that is intentional test behavior but surprising if reused.
- `PolyForOp` assigns every parsed region argument index type, so textual types are not part of its syntax contract.

## Test and Build Signals

- Compile success confirms that generated operation classes, custom directive signatures, and declared interface methods match this implementation.
- Parser/printer lit tests should round-trip all `test.*` syntax operations declared in `TestOpsSyntax.td`.
- Region-oriented tests should cover generic wrapped operations, pretty and non-pretty region forms, region argument naming, and implicit `test.return` terminators.
- Base64, keyword parsing, optional location, and custom operation-name tests provide focused signals for the smaller parser helpers.
