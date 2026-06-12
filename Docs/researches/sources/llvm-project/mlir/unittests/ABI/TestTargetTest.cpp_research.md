# Research: sources/llvm-project/mlir/unittests/ABI/TestTargetTest.cpp

## Purpose
This unit test file validates the test ABI target's classification behavior and parsing of serialized classification attributes.

## Important APIs/Data Structures
`TestTargetClassifyTest` owns an `MLIRContext`, `ModuleOp`, and `DataLayout`. It calls `mlir::abi::test::classify`. `TestTargetParseTest` owns an `OpBuilder`, captures diagnostics into `lastError`, and calls `parseClassificationAttr`. It constructs `DictionaryAttr`, `ArrayAttr`, `TypeAttr`, integer, boolean, and string attributes.

## Control Flow
Classification tests check return and argument handling for `NoneType`, narrow signed/signless integers, register-sized integers, `IndexType`, floating point, mixed function signatures, and a `FunctionType` that lacks a data layout interface. Parsing tests build dictionary attributes for valid direct, extend, indirect, ignore, and expand classifications, then verify rejected cases for missing required keys, unknown keys, missing coerced types, missing/invalid alignments, unknown kinds, and missing kind.

## Dependencies
The file depends on `mlir/ABI/Targets/Test/TestTarget.h`, DLTI, builders, builtin ops/types, diagnostics, MLIR context, and GoogleTest.

## Integration Points
It is compiled into `MLIRABITests`. It covers the public behavior of the test ABI target used to exercise generic ABI machinery without binding to a real platform ABI.

## Risks
Classification expectations encode the test target's policy, including extending narrow integers to 32 bits and ignoring types without data layout interfaces. Parser diagnostics are asserted by substring, so wording changes can affect tests. The tests do not exercise actual function rewrite transformations.

## Test/Build Signals
Passing tests confirm classification policy, resilience for non-data-layout types, successful parsing of supported classification encodings, and diagnostic rejection of malformed encodings.
