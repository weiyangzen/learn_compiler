# Research: sources/llvm-project/mlir/test/mlir-tblgen/directive-common.td

## Purpose
Tests directive-to-MLIR common declaration generation for clauses and enum attributes.

## Important APIs/Data Structures
Important records/classes include `TestDirectiveLanguage`; `TDLCV_vala`; `TDLCV_valb`; `TDLCV_valc`; `TDLC_ClauseA`. It includes `llvm/Frontend/Directive/DirectiveBase.td` .
Local definitions observed: `TestDirectiveLanguage`; `TDLCV_vala`; `TDLCV_valb`; `TDLCV_valc`; `TDLC_ClauseA`.

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`llvm/Frontend/Directive/DirectiveBase.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `mlir-tblgen -gen-directive-decl -directives-dialect=TDL -I %S/../../../llvm/include %s | FileCheck -match-full-lines %s`

Source length: 32 lines.
