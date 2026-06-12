# Research: sources/llvm-project/mlir/test/mlir-tblgen/rewriter-attributes-properties.td

## Purpose
This file tests declarative rewrite generation when matched and rewritten operations carry attributes and properties, including property storage/interface conversions.

## Important APIs/Data Structures
It defines `AOp`, `BOp`, `COp`, and `DOp` in a test dialect. `AOp`/`BOp` use an `I32Attr` attribute, while `COp`/`DOp` use `StringProp`. The rewrite patterns `test1` and `test2` match nested producer operations and reuse captured attributes or properties in replacement operations.

## Control Flow
`mlir-tblgen -gen-rewriters` emits `matchAndRewrite` structs. For `test1`, generated code captures `BOp`, reads `getProperties().getY()` for the attribute-backed property value, and assigns it into `AOp::Properties`. For `test2`, it captures a string property as `StringRef` and calls the generated setter on replacement properties.

## Dependencies
The file includes `mlir/IR/OpBase.td` and `mlir/IR/PatternBase.td`. It depends on the declarative pattern rewriter generator, generated op properties, and operation creation APIs.

## Integration Points
This test connects ODS operation definitions with DRR pattern generation. It is especially relevant as properties replace or supplement attributes in generated op state.

## Risks
Rewriter output is checked at generated C++ text level. A change in property accessor policy or create overload selection can require expected-output updates. Incorrect property conversion would cause rewrite-time type or storage bugs.

## Test/Build Signals
The run line invokes `mlir-tblgen -gen-rewriters ... | FileCheck %s`. Passing means attributes/properties are captured and rebuilt through the expected generated C++ paths.
