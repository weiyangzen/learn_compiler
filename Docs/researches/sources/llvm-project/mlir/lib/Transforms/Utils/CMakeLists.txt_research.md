# Research: sources/llvm-project/mlir/lib/Transforms/Utils/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines the `MLIRTransformUtils` library target for transformation utility implementations under `mlir/lib/Transforms/Utils`.

## Important APIs/Data Structures

- `add_mlir_library(MLIRTransformUtils ...)` declares the library target.
- Source entries include `CFGToSCF.cpp`, `CommutativityUtils.cpp`, `ControlFlowSinkUtils.cpp`, `CSE.cpp`, and other transform utility files in the same directory.
- `ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Transforms`.
- `LINK_LIBS PUBLIC` lists dependent MLIR libraries.

## Control Flow

CMake evaluates this file by creating one MLIR library target, attaching listed source files, adding public header search metadata, and linking public dependencies. There is no runtime control flow.

## Dependencies

The target links publicly against `MLIRAnalysis`, `MLIRCallInterfaces`, `MLIRControlFlowInterfaces`, `MLIRFunctionInterfaces`, `MLIRLoopLikeInterface`, `MLIRSideEffectInterfaces`, `MLIRSubsetOpInterface`, and `MLIRRewrite`.

## Integration Points

Other MLIR libraries and passes can depend on `MLIRTransformUtils` to reuse the utility implementations. The public link dependencies expose required interface and analysis libraries to downstream targets.

## Risks

Missing a utility source file here would compile headers but fail to provide implementations at link time. Missing a public dependency can surface as downstream link or include-order issues. Over-linking increases dependency surface, but the listed dependencies match the broad set of transform utility interfaces used by the directory.

## Test/Build Signals

The primary signal is whether `MLIRTransformUtils` configures, compiles, and links with all listed sources. Build failures in this target often indicate mismatched source lists, missing generated headers, or incomplete public dependencies.
