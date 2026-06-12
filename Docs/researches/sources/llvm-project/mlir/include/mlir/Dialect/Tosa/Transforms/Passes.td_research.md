# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/Transforms/Passes.td

## Purpose
Declares the TOSA dialect pass set for MLIR TableGen generation, including pass names, operation anchors, descriptions, dependent dialects, options, and constructors.

## Important APIs/Data Structures
Pass definitions include layerwise constant folding, shape inference, broadcast rank reshaping, optional decompositions, validation, transpose reduction, arith constant normalization, integer signless conversion, target environment attachment, TOSA 1.1-to-1.0 downgrade, i64 narrowing, f64 narrowing, and experimental input shape override.

Options include shape-expression folding, function-boundary conversion, strict spec alignment, invalid datatype allowance, target specification version/level/profiles/extensions, aggressive narrowing, and input shape `args`.

## Control Flow
TableGen emits pass declarations and registration code. Runtime behavior is implemented in corresponding C++ pass files, but pass option parsing and registration are generated from these records. `TosaAttachTarget` attaches target environment attributes to modules, and validation passes later consume them.

## Dependencies
It includes MLIR enum attribute and pass base TableGen files. Generated code depends on TOSA enum types such as `SpecificationVersion` and `Level`, plus declared dependent dialects such as func, tensor, and TOSA.

## Integration Points
`CMakeLists.txt` generates `Passes.h.inc`, enum includes, C API bindings, and docs from this file. `Passes.h` exposes the generated declarations. Command-line tools use the pass names such as `tosa-infer-shapes`, `tosa-validate`, and `tosa-attach-target`.

## Risks
Pass names and options are user-facing. Renaming or changing defaults can break pipelines. Validation options affect conformance enforcement, while aggressive narrowing options can intentionally risk data loss. Dependent dialect omissions can produce runtime failures when passes create or parse operations from those dialects.

## Test/Build Signals
Build signals include successful pass TableGen and enum generation. Test signals include `mlir-opt --help` pass visibility, pass option parsing tests, validation diagnostics, target environment attachment tests, and transform pipeline tests for narrowing, shape inference, and decomposition.
