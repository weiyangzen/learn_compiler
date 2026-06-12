# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTAttributes.h

## Purpose
Public C++ header for SMT dialect attributes.

## Important APIs/Data Structures
Includes MLIR attribute APIs, builtin attribute interfaces/attributes, forward declares `detail::BitVectorAttrStorage`, and includes generated `SMTAttributes.h.inc`.

## Control Flow
No runtime control flow is defined. The header exposes generated attribute classes such as `BitVectorAttr`.

## Dependencies
Depends on generated attr definitions from `SMTAttributes.td` and MLIR attribute infrastructure.

## Integration Points
Used by SMT dialect implementations, constants, parsers/printers, and operations needing bit-vector attributes.

## Risks
Generated storage declarations and custom attribute methods must match the implementation. Missing generated attr targets produce compile-time include failures.

## Test/Build Signals
C++ compilation validates generated declarations. Attribute tests should parse, print, verify, and query bit-vector constants through the generated class APIs.
