# Research: sources/llvm-project/mlir/test/mlir-tblgen/dialect-interface.td

## Purpose
Tests generated dialect interface declarations for default methods, extra declarations, and pure virtual methods.

## Important APIs/Data Structures
Important records/classes include `NoDefaultMethod`; `WithDefaultMethodInterface`; `OnlyDeclarationInterfaceWithExtraDecls`; `PureVirtualInterface`. It includes `mlir/IR/Interfaces.td` .
Local definitions observed: `NoDefaultMethod`; `WithDefaultMethodInterface`; `OnlyDeclarationInterfaceWithExtraDecls`; `PureVirtualInterface`.

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/Interfaces.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `mlir-tblgen -gen-dialect-interface-decls -I %S/../../include %s | FileCheck %s --check-prefix=DECL`

Source length: 96 lines.
