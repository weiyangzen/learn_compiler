# Research: sources/rust/compiler/rustc_mir_transform/src/add_moves_for_packed_drops.rs

## Purpose
This pass prevents dropping fields from unaligned packed-struct addresses. When a `Drop` terminator targets a place whose projection may be unaligned, it moves the value into a temporary local and drops the temporary instead.

## Important APIs/data structures
`AddMovesForPackedDrops` implements `crate::MirPass`. It uses `MirPatch` to insert statements and blocks, `util::place_unalignment` to detect unaligned places, and MIR `Drop`, `StorageLive`, `StorageDead`, `Rvalue::Use(Operand::Move(..))`, and `WithRetag::Yes` constructs to materialize the temporary.

## Control flow
The pass builds a `MirPatch`, computes a post-analysis typing environment, and scans each block terminator. For unaligned `Drop` places it calls `add_move_for_packed_drop`. That helper creates a new temp of the place type, inserts `StorageLive(temp)` and `temp = move place` before the original terminator, rewrites the terminator to drop `temp`, and adds a trailing block that marks the temp `StorageDead` before jumping to the original target.

## Dependencies
The pass depends on MIR patching utilities, type queries for place types, tracing, and `crate::util::place_unalignment`.

## Integration points
It sits at the analysis-to-runtime phase boundary, which is why it explicitly chooses `TypingEnv::post_analysis`. It preserves the original drop metadata (`unwind`, `replace`, `drop`, `async_fut`) while changing the dropped place, so it integrates with drop elaboration, async drop metadata, and cleanup paths.

## Risks
Moving out of the original place changes the shape of MIR around drop, so source local lifetimes and storage must remain balanced. The pass intentionally preserves cleanup-ness on the new storage-dead block; a mismatch could corrupt unwind cleanup behavior. If `place_unalignment` misses packed projections, codegen could still receive unaligned drop glue references.

## Test/build signals
Relevant tests include `repr(packed)` structs containing `Drop` fields, nested field projections, cleanup drops, and async-drop-bearing terminators. MIR validation should show a temp, explicit storage live/dead, and a drop of the temp rather than a drop of the packed field.
