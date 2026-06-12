# Research: sources/rust/compiler/rustc_mir_transform/src/remove_place_mention.rs

## Purpose
This required cleanup pass removes `PlaceMention` statements, which have no codegen effect when undefined-behavior preservation is not requested.

## Important APIs/Data Structures
The pass type is `RemovePlaceMention`. It operates directly on `Body` basic blocks and `StatementKind::{PlaceMention, Nop}`.

## Control Flow
`is_enabled` returns false when `-Zmir-preserve-ub` is active. `run_pass` iterates through all basic blocks with `as_mut_preserves_cfg` and retains only statements that are not `PlaceMention` or `Nop`.

## Dependencies
The file depends on MIR core types, `TyCtxt`, session unstable options, and tracing.

## Integration Points
The pass runs in cleanup/lowering sequences where marker statements should not reach codegen. It complements other marker-removal passes such as storage marker and ZST cleanup.

## Risks
`PlaceMention` can preserve UB-observable reads in diagnostic or experimental modes. The `mir_preserve_ub` guard is therefore significant; removing mentions under that flag would alter UB preservation behavior.

## Test/Build Signals
Signals include MIR dumps showing `PlaceMention` removal when allowed, `-Zmir-preserve-ub` tests, and codegen validation that no code is emitted for these statements.
