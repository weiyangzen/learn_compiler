# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IR/TransformTypes.td

## Purpose
Declares the concrete Transform dialect types used to model handles to payload operations, handles to payload SSA values, and transform parameters.

## Important APIs/data structures
Defines parameter types `!transform.affine_map`, `!transform.any_param`, `!transform.param<type>`, and `!transform.type`; handle types `!transform.any_op`, `!transform.any_value`, `!transform.op<name>`, and `!transform.normalized_op<normal_forms>`. It also defines TableGen constraints `Transform_ConcreteOpType`, `TransformAnyHandle`, and `TransformAnyParamTypeOrAnyHandle`.

## Control flow
The file has no executable control flow. Semantics are encoded through generated parser/printer/verifier code and interface methods. `ParamType` and `NormalizedOpType` request custom verification declarations.

## Dependencies
Depends on `AttrTypeBase.td`, `TransformInterfaces.td`, and `TransformDialect.td`. The declared types implement Transform type interfaces that check payload association validity at interpreter time.

## Integration points
Used by Transform dialect ops for operand/result constraints and by `TransformState` when validating mappings from transform SSA values to payload operations, payload values, or attributes.

## Risks
Type/interface mismatches can make op definitions accept values that cannot be mapped safely. `OperationType` string names must match payload operation names exactly. Normal-form parameters depend on stable attribute-interface semantics.

## Test/build signals
Signals include successful TableGen generation of type defs and parser/printer tests for all mnemonics. Verifier tests should cover invalid parameter element types, operation-name handles, and duplicate or invalid normal forms.
