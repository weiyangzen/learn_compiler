# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/CMakeLists.txt

## Purpose
Configures include-time generation for the OpenACC dialect, its directive common TableGen file, dialect docs, enums, attributes, op interfaces, and type interfaces.

## Important APIs/data structures
It adds `Transforms`, generates `AccCommon.td` from LLVM frontend OpenACC directive definitions, declares the `OpenACCOps` dialect, generates dialect docs, enum and attribute includes from `OpenACCOps.td`, adds `OpenACCOpsInterfaces`, and generates `OpenACCTypeInterfaces` includes.

## Control flow
CMake first delegates to transforms, then generates directive-common definitions, dialect artifacts, documentation, attribute/enum definitions, and interfaces in sequence.

## Dependencies
Depends on `${LLVM_MAIN_INCLUDE_DIR}/llvm/Frontend/OpenACC/ACC.td`, `OpenACCOps.td`, `OpenACCTypeInterfaces.td`, MLIR CMake TableGen helpers, and the local transforms subdirectory.

## Integration points
Generated files are included by `OpenACC.h` and implementation sources. The directive common generation ties MLIR OpenACC IR to LLVM frontend directive metadata.

## Risks
The dialect docs target depends on `acc_common_td`; missing that dependency could make docs generation race. Attribute generation uses `-attrdefs-dialect=acc`, which must match the dialect namespace.

## Test/build signals
Successful generation of directive common, op dialect, enum, attribute, op interface, and type interface files is the main signal. Building the OpenACC dialect validates generated include availability.
