# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-format-spec.td

## Purpose
This file verifies valid declarative operation assembly format syntax. It covers accepted directive shapes and confirms that the format verifier does not reject legal combinations of directives, literals, optional groups, `oilist`, custom directives, and inferred type coverage.

## Important APIs/Data Structures
The core test scaffold is `TestDialect` plus `TestFormat_Op<string fmt, list<Trait> traits>`. The individual operation definitions exercise `attr-dict`, `attr-dict-with-keyword`, `custom<MyDirective>`, `functional-type`, `operands`, `regions`, `type(results)`, `successors`, `type(operands)`, valid literal tokens, `oilist`, optional groups, string arguments to custom directives, and type coverage via constraints and traits. It uses `Arguments`, `Results`, `AttrSizedOperandSegments`, `SameOperandsAndResultType`, `SameTypeOperands`, `AllTypesMatch`, and `InferTypeOpInterface`.

## Control Flow
The file has declarative test flow only. `mlir-tblgen -gen-op-decls` validates each operation and FileCheck primarily asserts absence of errors. Coverage examples progressively show how explicit `type(...)`, `functional-type(...)`, and type-equality traits satisfy the generated parser/printer type requirements.

## Dependencies
It includes `mlir/IR/OpBase.td` and `mlir/Interfaces/InferTypeOpInterface.td`. The test relies on standard MLIR TableGen type and attribute constraints, operand/result segment traits, and type inference interfaces.

## Integration Points
The file is a specification-style regression test for dialect authors who use `assemblyFormat`. It integrates with the op-declaration generator rather than generated implementation checks, ensuring the format language accepts intended syntax before downstream parser/printer generation.

## Risks
Because checks are mostly `CHECK-NOT: error`, a malformed or incomplete run line could hide missing positive coverage. The examples are still meaningful because they force the declarative verifier to accept complex combinations that historically trigger false positives.

## Test/Build Signals
The run line is `mlir-tblgen -gen-op-decls -I %S/../../include %s -o=%t`. Passing indicates all listed formats are accepted by the assembly-format verifier.
