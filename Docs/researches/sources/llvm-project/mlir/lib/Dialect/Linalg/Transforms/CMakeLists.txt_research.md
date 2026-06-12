# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/CMakeLists.txt

## Purpose

This `CMakeLists.txt` defines the `MLIRLinalgTransforms` dialect library. It collects the Linalg transformation implementation files into one build target, declares generated-pass dependencies, and publishes the MLIR dialect/interface/utility libraries needed by downstream users.

For the listed subset, this file is the build integration point that compiles `BufferizableOpInterfaceImpl.cpp`, `ConstantFold.cpp`, `ConvertConv2DToImg2Col.cpp`, `ConvertToDestinationStyle.cpp`, `DataLayoutPropagation.cpp`, `DecomposeGenericByUnfoldingPermutation.cpp`, `DecomposeLinalgOps.cpp`, and `DropUnitDims.cpp`.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRLinalgTransforms ...)` is the main CMake API. It creates the Linalg transforms library target.
- The source list enumerates the transform compilation units and includes this group's files among many sibling Linalg transforms.
- `ADDITIONAL_HEADER_DIRS` exposes `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Linalg`.
- `DEPENDS MLIRLinalgPassIncGen` ensures generated pass declarations from TableGen are available before this library builds.
- `LINK_LIBS PUBLIC` declares the public link interface, including Affine, Arith, Bufferization-adjacent transform utilities, DestinationStyleOpInterface, Linalg dialect/utils, Tensor, MemRef, SCF, Vector, SparseTensor, Transform utilities, and other support libraries.

## Control Flow

CMake configures the target by first registering all listed `.cpp` sources as one dialect library. Generated pass headers are ordered via the `DEPENDS` clause. Consumers that link against `MLIRLinalgTransforms` inherit the `PUBLIC` link dependencies, which allows transform entry points and passes to reference dialect ops, interfaces, and utility APIs at compile and link time.

There is no runtime control flow in this file, but source ordering matters as a build manifest: adding a new transform implementation without listing it here would leave it out of the library, and using a new dialect/interface API without adding the corresponding link library can cause link failures.

## Dependencies

- Generated pass definitions: `MLIRLinalgPassIncGen`.
- Core dialects and interfaces: Affine, Arith, Complex, Func, Index, Linalg, MemRef, SCF, SparseTensor, Tensor, Vector, DestinationStyleOpInterface, InferTypeOpInterface, SubsetOpInterface, ValueBoundsOpInterface.
- Transform and utility libraries: AffineUtils, ArithTransforms/Utils, DialectUtils, FuncTransforms, LinalgUtils, MemRefTransforms, ShardTransforms, SCFTransforms, TensorTilingInterfaceImpl, Transforms, TransformUtils, VectorTransforms/Utils, VectorToSCF.
- Header directory from the MLIR Linalg include tree.

## Integration Points

- Pass and pattern registration code elsewhere links this target to access the transform population functions implemented by the source files.
- Files that include generated pass bases, such as `DataLayoutPropagation.cpp` and `DropUnitDims.cpp`, rely on `MLIRLinalgPassIncGen`.
- Bufferization, destination-style, tensor, memref, and vector-related transforms in this target require the corresponding public libraries so downstream tools do not have to rediscover all transitive requirements.
- MLIR tools such as optimization drivers indirectly pick up these transforms by linking or loading the Linalg transform library.

## Risks

- Missing a source file in the list silently omits its functions from the library until a downstream unresolved symbol or absent pattern exposes it.
- Missing or stale `LINK_LIBS PUBLIC` entries can produce platform-dependent link failures, especially when a transform starts using a new dialect op or interface.
- The target is broad; changes to public dependencies can affect many downstream tools even if only one transform file needed the dependency.
- Generated pass dependency drift is possible if files include new generated headers but `DEPENDS` is not updated.

## Test/build signals

- A successful build of `MLIRLinalgTransforms` is the primary signal.
- Link failures mentioning transform functions, dialect ops, or generated pass symbols usually point back to this manifest.
- The local transform files that include `mlir/Dialect/Linalg/Passes.h.inc` validate the `MLIRLinalgPassIncGen` dependency.
- MLIR regression tests that invoke Linalg transform passes validate that the target includes all required implementation units.
