# Research: sources/rust/compiler/rustc_mir_transform/src/remove_storage_markers.rs

## Purpose
This required cleanup pass removes `StorageLive` and `StorageDead` markers when they will not be emitted as lifetime markers during codegen.

## Important APIs/Data Structures
The pass type is `RemoveStorageMarkers`. It filters `StatementKind::StorageLive`, `StatementKind::StorageDead`, and `StatementKind::Nop`.

## Control Flow
`is_enabled` requires `mir_opt_level() > 0` and `!sess.emit_lifetime_markers()`. `run_pass` iterates through all basic blocks preserving CFG and retains only non-storage-marker statements.

## Dependencies
The file uses MIR core types, `TyCtxt`, session options, and tracing.

## Integration Points
It runs before codegen-oriented phases where storage markers no longer carry value unless requested as lifetime markers. It also simplifies later MIR by removing non-semantic statements.

## Risks
The gate must respect `emit_lifetime_markers`; otherwise backend lifetime marker emission could be lost. Removing markers can affect analyses that still depend on storage liveness, so pipeline placement matters.

## Test/Build Signals
Signals include MIR dumps with/without lifetime marker emission, LLVM lifetime marker codegen tests, and validation that CFG-preserving statement filtering does not disturb terminators.
