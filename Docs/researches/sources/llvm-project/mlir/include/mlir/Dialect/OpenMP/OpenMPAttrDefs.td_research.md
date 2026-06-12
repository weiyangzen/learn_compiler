# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPAttrDefs.td

## Purpose

`OpenMPAttrDefs.td` defines OpenMP dialect attributes used to carry atomic lowering controls, declare-target metadata, runtime flags, task dependency arrays, and OpenMP version metadata.

## Important APIs and Data Structures

- `OpenMP_Attr` is the base TableGen class for OpenMP attribute definitions.
- `AtomicControlAttr` stores `ignore_denormal_mode`, `fine_grained_memory`, and `remote_memory`.
- `DeclareTargetAttr` stores optional `device_type`, `capture_clause`, and `automap`.
- `FlagsAttr` stores runtime lowering flags including debug kind, oversubscription assumptions, thread-state assumptions, nested-parallelism assumptions, GPU library disabling, and device version.
- `TaskDependArrayAttr` is a typed array attribute over `ClauseTaskDependAttr`.
- `VersionAttr` stores a numeric OpenMP version.

## Control Flow

This is declarative TableGen. Attribute definitions are consumed by TableGen to generate C++ attribute classes, builders, parsers/printers, and accessors. Assembly formats are mostly struct-like forms, so parsing and printing flow through generated attribute support.

## Dependencies

The file includes OpenMP dialect, enum, operation-interface, and type-interface definitions plus MLIR attribute/type base and common attribute constraints. It depends on enum attributes such as `DeclareTargetDeviceTypeAttr`, `DeclareTargetCaptureClauseAttr`, and `ClauseTaskDependAttr`.

## Integration Points

Generated attributes are included through `OpenMPOpsAttributes.h` and used by dialect operations, offload utilities, declare-target interfaces, and module-level metadata. `VersionAttr` is set and read by helpers in `OpenMPOffloadUtils.h`.

## Risks

Attribute parameter defaults become ABI-like behavior for textual IR and frontends. Changing names, defaults, or assembly formats can break round-trip tests and downstream consumers. `TaskDependArrayAttr` depends on the task-depend enum definitions staying compatible with generated clause operand code.

## Test and Build Signals

Build signals are successful generation of `OpenMPOpsAttributes.h.inc` and `.cpp.inc`. Test signals include textual MLIR parse/print round trips for OpenMP attributes, verifier checks for attributes embedded in operations, and frontend/offload utility tests that inspect module flags and version attributes.
