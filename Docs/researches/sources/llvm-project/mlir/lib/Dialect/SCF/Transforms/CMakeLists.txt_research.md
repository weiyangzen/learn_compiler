# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSCFTransforms` library. The target collects SCF transformation passes, pattern implementations, and external interface implementations into a public MLIR library that other dialect libraries, tools, and transform ops can link against.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRSCFTransforms ...)` creates the transform library target.
- Listed sources include buffer deallocation and bufferizable interface implementations, forall/for conversion passes, loop canonicalization, pipelining, range folding, specialization, parallel loop transforms, rotate/uplift/wrap transformations, structural type conversions, and tiling support.
- `ADDITIONAL_HEADER_DIRS` points to `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/SCF`.
- `DEPENDS MLIRSCFPassIncGen` ensures generated pass declarations are available.
- Public link dependencies include Affine, Arith, Bufferization, DestinationStyleOpInterface, dialect utilities, Index, IR, MemRef, Pass, SCF dialect/utils, side-effect interfaces, Support, Tensor transforms, general transforms, and transform utils.

## Control Flow

During configuration, CMake records all SCF transform implementation files into one library. The generated pass include target is built before the library. Consumers that link `MLIRSCFTransforms` receive the public dependencies needed by the transformation implementations and external interface models.

## Dependencies

- Generated pass target: `MLIRSCFPassIncGen`.
- This target directly includes the listed transformation source files, including `ForToWhile.cpp`, `ForallToFor.cpp`, `BufferizableOpInterfaceImpl.cpp`, and `BufferDeallocationOpInterfaceImpl.cpp`.
- Public library dependencies provide dialect operation definitions, pass infrastructure, rewrite utilities, bufferization analysis, tensor transforms, and SCF utilities.

## Integration Points

- Pass factory functions generated from SCF pass TableGen declarations link through this library.
- `SCFTransformOps.cpp` links against `MLIRSCFTransforms` to invoke these transformations from transform dialect ops.
- Tools such as `mlir-opt` need this library to register and run SCF passes and bufferization/deallocation interface models.

## Risks

- Adding a new transform source without adding the required public link dependency can compile locally but fail at link time for downstream targets.
- Removing `MLIRSCFPassIncGen` would break sources that include generated pass `.inc` files.
- This library aggregates many transformations, so changes in low-level dependencies such as Bufferization or Tensor transforms can affect apparently unrelated SCF pass builds.

## Test/build signals

- A clean build of `MLIRSCFTransforms` validates generated pass include ordering and link closure.
- SCF pass tests in MLIR exercise most sources included by this target.
- Link failures from transform dialect ops, `mlir-opt`, or downstream dialects often point back to this CMake dependency list.
- Interface model tests require this library to be linked so registry registration functions are available.
