# Research: sources/llvm-project/mlir/unittests/Dialect/SMT/AttributeTest.cpp

## Purpose
This file tests SMT bit-vector attribute construction, parsing, printing, diagnostics, and integer-width edge cases.

## Important APIs/Data Structures
The main APIs are `smt::BitVectorAttr::get`, `getChecked`, `getValue`, `getValueAsString`, and `BitVectorType::get`. It uses `APInt`, `MLIRContext`, `Diagnostic`, and `SMTDialect`.

## Control Flow
Tests load the SMT dialect and then cover invalid minimum bit width, binary and hexadecimal parser/printer round trips, missing leading `#`, out-of-range numeric construction, and `UINT64_MAX` construction for 64- and 65-bit widths.

## Dependencies
The file depends on SMT attributes, SMT dialect/types, MLIR diagnostics/context, APInt through the attribute API, and GoogleTest.

## Integration Points
Bit-vector attributes are core constants for SMT IR. Parser/printer stability matters for textual IR and solver-facing transformations.

## Risks
Diagnostic handlers are registered after failed construction in two tests, so future diagnostic emission timing changes could affect expectations. Width handling must avoid truncation beyond requested bit-vector sizes.

## Test/Build Signals
Passing tests confirm bit-vector attributes reject invalid forms and preserve canonical binary/hex printing.
