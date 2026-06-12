# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/CMakeLists.txt

## Purpose
Defines CMake/TableGen rules for Linalg IR generated artifacts: named structured ops from YAML, dialect ops, enums, attributes, documentation, structured/relayout ops, and interfaces.

## Important APIs/data structures
- `add_linalg_ods_yaml_gen(yaml_ast_file output_file)` runs `mlir-linalg-ods-yaml-gen` to generate ODS declarations and C++ implementation includes from YAML.
- `LinalgOdsGen` aggregates YAML-generated named structured op artifacts.
- `add_mlir_dialect(LinalgOps linalg)` creates the main dialect generation target.
- TableGen rules emit `LinalgOpsEnums`, `LinalgOpsAttrDefs`, `LinalgStructuredOps`, `LinalgRelayoutOps`, and `LinalgInterfaces` include files.
- `add_mlir_interface(RelayoutOpInterface)` is deliberately placed before updating `LLVM_TARGET_DEPENDS` to avoid dependency cycles.

## Control flow
The file first declares the YAML generation helper and relayout interface. It clears and repopulates `LLVM_TARGET_DEPENDS`, generates YAML-based ODS, wires a short aggregate target, then emits dialect, enum, attribute, documentation, structured op, relayout op, and interface generated fragments in sequence.

## Dependencies
Depends on `MLIR_LINALG_ODS_YAML_GEN_EXE`, `MLIR_LINALG_ODS_YAML_GEN_TARGET`, `LinalgNamedStructuredOps.yaml`, and MLIR CMake/TableGen macros. Generated artifacts are consumed by `Linalg.h` and `LinalgInterfaces.h`.

## Integration points
The generated named structured op declarations feed Linalg ODS. The `mlir-headers` dependency on `LinalgOdsGen` makes generated Linalg headers available to external consumers. Documentation generation depends on `LinalgOdsGen`.

## Risks
The comments call out a dependency-cycle hazard between `mlir-headers`, `mlir-generic-headers`, interface generation, and YAML-generated files. Moving `add_mlir_interface` or changing `LLVM_TARGET_DEPENDS` timing can reintroduce cycles. Generated file and target dependencies must be both file-level and target-level for CMake correctness.

## Test/build signals
The primary signal is a successful build of `LinalgOdsGen`, `MLIRLinalgOpsEnumsIncGen`, `MLIRLinalgOpsAttributesIncGen`, `MLIRLinalgStructuredOpsIncGen`, `MLIRLinalgRelayoutOpsIncGen`, and `MLIRLinalgInterfacesIncGen`. Documentation generation through `LinalgOpsDocGen` additionally validates generated ODS availability.
