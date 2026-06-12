# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpFormatGen.h

## Purpose
`OpFormatGen.h` exposes the operation assembly-format generator entry point used by MLIR's operation definition generator. It is intentionally narrow: it forward-declares the two TableGen-side types it needs and declares one function that adds generated parse/print support for an operation.

## Important APIs and Data Structures
- `mlir::tblgen::generateOpFormat(const Operator &constOp, OpClass &opClass, bool hasProperties)`: generates declarative assembly parser/printer methods for an `Operator` into an `OpClass`.
- Forward declarations:
  - `mlir::tblgen::Operator`: TableGen wrapper for an ODS operation record.
  - `mlir::tblgen::OpClass`: code-generation abstraction for the emitted C++ op class.

No concrete data structures are defined in this header. All element modeling, parsing, verification, and code emission state lives in `OpFormatGen.cpp`.

## Control Flow
There is no runtime control flow in the header. It participates in compile-time integration by making `generateOpFormat` available to other mlir-tblgen implementation files. The actual implementation decides whether an op has an `assemblyFormat`, parses it, verifies it, emits parser/printer methods, or only emits property helper support.

## Dependencies
- Uses only namespace declarations and forward declarations, so this header avoids pulling in heavy MLIR TableGen or LLVM headers.
- The implementation depends on `FormatGen.h`, `OpClass.h`, and MLIR TableGen `Operator` APIs, but consumers of the header do not need those definitions merely to include it.

## Integration Points
- Included by operation-generation code that needs to add declarative assembly format support to generated operation classes.
- The `hasProperties` parameter connects this interface to MLIR's op property storage model. Callers decide whether the generated format code should route inherent attributes/properties through generated `Properties`.
- The header sits at the boundary between generic op class generation and the specialized declarative assembly format subsystem.

## Risks
- Because the function accepts `const Operator &` but the implementation casts away constness, future users may assume stronger const behavior than actually exists.
- The boolean `hasProperties` is not self-describing at call sites; passing the wrong value changes emitted parser/printer storage behavior.
- The small public surface means most behavior is hidden in the implementation, so downstream code must rely on generated output tests rather than header-level contracts.

## Test/Build Signals
- Build signal: any target compiling operation generation code should include this header without needing full `Operator` or `OpClass` definitions at include time.
- Link signal: users of `generateOpFormat` must link the `OpFormatGen.cpp` object into `mlir-tblgen`.
- Functional signal: generated op classes with declarative assembly formats should contain correct `parse` and `print` methods, while ops without declarative formats should still build.
