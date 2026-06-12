# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-format.td

## Purpose
This file checks generated C++ parser/printer snippets for selected declarative op-format features. Unlike the spec files that focus on acceptance or rejection, this one verifies exact emitted implementation fragments from `-gen-op-defs`.

## Important APIs/Data Structures
The test scaffold defines `TestDialect` and `TestFormat_Op`. The operation cases cover custom directives with string literal substitutions (`$_builder`, `$_ctxt`, escaped strings), `prop-dict`, optional groups with else branches, default-valued attributes, optional custom directives, and `ref(...)` for regions and successors.

## Control Flow
The generator emits `parse` and `print` methods per operation. FileCheck asserts the control flow for optional parsing, including `parseOptionalQuestion`, `parseOptionalKeyword`, `OptionalParseResult`, and print-time conditionals based on attributes or operands. Region and successor reference examples verify that already-bound entities are passed to custom parse/print hooks.

## Dependencies
The file includes `mlir/IR/OpBase.td`. It depends on the op definition generator, declarative assembly format code emitter, property support, and generated parser/printer helper conventions.

## Integration Points
This test is a direct integration point between TableGen format syntax and generated C++ code used by dialect operations. It protects substitutions in custom directive arguments and correct parse/print handling for optional groups, properties, regions, and successors.

## Risks
The checks match concrete generated C++ text, so benign formatting or helper-name changes can break the test. Because it verifies code snippets rather than executing generated code, it is strongest as a regression signal for generator output shape.

## Test/Build Signals
The run line is `mlir-tblgen -gen-op-defs -I %S/../../include %s | FileCheck %s`. Passing confirms the expected parser/printer implementation is emitted for the covered assembly-format constructs.
