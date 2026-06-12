# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRTosaTransforms` dialect library. It collects the TOSA transform pass implementations into one MLIR library target and declares the generated pass header dependency plus public link dependencies needed by downstream TOSA pipelines.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRTosaTransforms ...)` is the only build API in this file.
- The source list includes TOSA transform passes such as target attachment, constant normalization, integer signless conversion, transpose/depthwise decomposition, shape inference, broadcast preparation, validation, profile compliance, and narrowing/input-shape transforms.
- `ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Tosa/Transforms`.
- `DEPENDS MLIRTosaPassIncGen` ensures generated pass declarations are available.
- `LINK_LIBS PUBLIC` exports dependencies on `MLIRFuncDialect`, `MLIRFuncTransformOps`, `MLIRPass`, `MLIRTosaDialect`, `MLIRTransformUtils`, and `MLIRFuncTransforms`.

## Control Flow

CMake consumes this file during MLIR configuration. The command creates one library target from the listed `.cpp` files, wires in generated pass headers, and propagates public link requirements. There is no runtime control flow.

## Dependencies

The file depends on MLIR's CMake helper macros being available in the enclosing build. Its listed transform sources depend on the generated pass include target `MLIRTosaPassIncGen`; the resulting library depends publicly on TOSA IR, pass infrastructure, function dialect/transform utilities, and general transform utilities.

## Integration Points

This target is the build integration point for TOSA transform passes under `mlir/lib/Dialect/Tosa/Transforms`. Other MLIR tools, pipelines, or libraries that need these passes link against `MLIRTosaTransforms`. Adding a new TOSA transform implementation generally requires adding its `.cpp` file here and ensuring generated pass definitions are present in the pass tablegen target.

## Risks

- Omitting a new transform source from the list can leave pass declarations generated but no implementation linked.
- Missing public link dependencies can surface as downstream link errors rather than local compile errors.
- The broad source list means unrelated pass changes can affect the same library target and rebuild/link surface.

## Test/build signals

Primary validation is build-system driven: configuring and building `MLIRTosaTransforms` should compile all listed sources and resolve `MLIRTosaPassIncGen`. Runtime pass coverage is expected through MLIR TOSA transform tests that link or load this library; this file itself has no direct executable behavior.
