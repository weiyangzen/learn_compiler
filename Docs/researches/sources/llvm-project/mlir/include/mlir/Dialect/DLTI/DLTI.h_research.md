# Research: sources/llvm-project/mlir/include/mlir/Dialect/DLTI/DLTI.h

## Purpose
Declares the public C++ surface for the DLTI dialect and its query helpers.

## Important APIs/Data Structures
Important APIs are `dlti::query(Operation *, ArrayRef<DataLayoutEntryKey>, DataLayoutEntryKey)`, the string-key overload, and generated `DLTIAttrs.h.inc`/`DLTIDialect.h.inc` classes.

## Control Flow
Query helpers traverse DLTI-bearing attributes associated with an operation using structured key paths and a fallback key, returning `FailureOr<Attribute>`. Generated classes provide concrete attribute and dialect APIs.

## Dependencies
Includes data layout interfaces, `DLTIBase.h`, and `Support/LLVM.h`, plus generated DLTI attribute and dialect declarations.

## Integration Points
Used by target/data-layout consumers and transform ops that need to look up DLTI maps, data layout specs, or target device/system specs on IR operations.

## Risks
Queries can fail when attributes are absent, nested keys are malformed, or values do not implement the expected interfaces. Callers must not assume a successful result.

## Test/Build Signals
Build signals include generated DLTI includes and compilation of query implementations. Tests should cover nested map queries, fallback behavior, missing keys, and typed data layout entries.
