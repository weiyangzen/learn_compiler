# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/SparseTensorDialect.cpp

## Purpose

`SparseTensorDialect.cpp` is the main implementation file for sparse tensor dialect attributes, types, operations, helper utilities, parsing/printing, verification, folding, and dialect registration. It connects custom sparse tensor encoding syntax to MLIR affine maps, storage layout metadata, operation semantics, and generated ODS declarations.

## Important APIs/data structures

- Storage layout helpers: `StorageLayout::foreachField()`, `foreachFieldAndTypeInSparseTensor()`, `getNumFields()`, `getNumDataFields()`, and `getFieldIndexAndStride()`.
- Attribute APIs: `SparseTensorDimSliceAttr` parse/print/verify/static helpers and `SparseTensorEncodingAttr` mutation, query, parse, print, verify, shape/coordinate translation, COO segment, and encoding validation methods.
- Type helpers: `SparseTensorType::isCOOType()`, `getCOOType()`, `getSparseTensorEncoding()`, and `StorageSpecifierType::get/getChecked()`.
- Map utilities: `inferLvlToDim()`, `inverseBlockSparsity()`, `getBlockSize()`, `isBlockSparsity()`, `toDim()`, `toLvl()`, and `hasAnyNonIdentityOperandsOrResults()`.
- Operation methods include verifiers, builders, folders, return-type inference, custom parsers/printers, canonicalization, and region interface methods for many sparse tensor ops.
- Dialect setup: `SparseTensorDialect::materializeConstant()` and `initialize()`.

## Control Flow

Storage layout enumeration derives field order from level types, COO segmenting, value memory, and final storage specifier metadata. Encoding parsing reads a dictionary-like `<{ ... }>` body, delegates `map =` parsing to `DimLvlMapParser`, normalizes optional dimension slices, parses bit widths and explicit/implicit values, infers `lvlToDim` when possible, and constructs a checked encoding attribute.

Encoding verification first checks bit widths and level-type structural constraints, including COO singleton runs, batch placement, SoA legality, dense-after-nonunique rejection, and n-out-of-m limitations. It then checks rank consistency, inverse-map coherence, supported dimension slices, tensor-shape rank, and explicit/implicit value type rules.

Operation verification is localized by op. Examples include pack/unpack field checks for `AssembleOp` and `DisassembleOp`, rank/shape conversion checks for `ConvertOp`, coordinate rank checks for `CrdTranslateOp`, buffer element checks for `ToPositionsOp`/`ToCoordinatesOp`/`ToValuesOp`, region/yield checks for higher-order unary/binary/reduce/select ops, sparse iteration parser/printer/region checks, and COO reorder checks. Folding handles identity conversions, coordinate translations, reinterpret-map cancellation, storage-specifier get-after-set, and redundant COO reorder.

## Dependencies

The file depends on the local `Detail/DimLvlMapParser.h`, sparse tensor IR headers, storage layout/type helpers, MLIR arith/bufferization/complex dialects, static value utilities, builders, dialect implementation, operation implementation, pattern matching, LLVM type switches, and generated sparse tensor attr/type/op include files.

## Integration Points

This file is the implementation hub for the sparse tensor IR dialect. It consumes the detail parser files in this work item, declares promised bufferization interfaces later attached by `BufferizableOpInterfaceImpl.cpp`, provides storage field enumeration used by `SparseAssembler.cpp`, and exposes helpers used by sparse tensor transforms and pipelines. Generated ODS code calls custom parse/print helpers such as `parseLevelRange`.

## Risks

This file has high semantic density: changes to encoding verification can invalidate many transform assumptions, while changes to storage field order affect ABI-like externalization and pack/unpack expectations. Null affine maps sometimes mean identity or failed inference depending on context, so callers must preserve those distinctions. Region verifiers must stay aligned with custom parsers/printers. Generated includes make build failures sensitive to declaration order and custom hook signatures.

## Test/build signals

Signals include sparse tensor dialect parse/print tests, verifier negative tests, canonicalization/folding tests, sparse iteration syntax tests, encoding shape translation tests, and transform tests that rely on storage layout. Build signals include successful generation and compilation of sparse tensor attr/type/op classes and dialect registration.
