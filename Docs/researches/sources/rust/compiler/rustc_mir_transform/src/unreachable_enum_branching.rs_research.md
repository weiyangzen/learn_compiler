# Research: sources/rust/compiler/rustc_mir_transform/src/unreachable_enum_branching.rs

## Purpose
This MIR optimization removes or redirects enum `SwitchInt` branches that target impossible discriminants. It uses enum layout information to identify inhabited variants and patches switch targets for uninhabited or otherwise unreachable enum branches.

## Important APIs and Data Structures
`UnreachableEnumBranching` implements `MirPass` and is enabled above MIR opt level 0. Helper functions include `get_discriminant_local`, `get_switched_on_type`, and `variant_discriminants`.

The pass uses `FxHashSet<u128>` for allowed discriminant values and `MirPatch` to create an unreachable block and patch terminators.

## Control Flow
For each non-cleanup block, the pass checks for the MIR pattern where the last statement assigns `Rvalue::Discriminant(place)` to a local and the terminator switches on `Move` of that local. It then obtains the enum type and attempts to compute layout. If layout is unavailable but the type exposes a variant range, it still derives discriminants from type metadata.

The pass compares explicit switch values against the allowed discriminants. Branches for values not allowed are redirected to a shared unreachable block. If at most one allowed variant remains unrepresented and the otherwise block is not already empty unreachable, it may convert the otherwise path into an explicit last-variant branch and make otherwise unreachable.

## Dependencies
The file depends on MIR `SwitchInt`, discriminant rvalues, `BasicBlockData`, and `MirPatch`. It uses `TyCtxt::layout_of`, `TyAndLayout`, `rustc_abi::Variants`, and enum discriminant queries on `Ty`.

## Integration Points
This pass feeds later unreachable propagation and simplification by making impossible enum variants explicit as unreachable CFG paths. It also improves switch precision for codegen by converting otherwise cases into explicit variant targets when possible.

## Risks
The pass is only correct for the specific discriminant-local pattern it recognizes. Generic layout failures require fallback logic, and incorrect discriminant calculation would miscompile matches. Cleanup blocks are skipped to avoid interfering with unwind control flow. Replacing otherwise must avoid losing a valid catch-all path when more than one allowed variant remains.

## Test and Build Signals
Good tests include enums with uninhabited variants, single-variant enums, generic enum layouts, matches with otherwise arms, cleanup blocks, and already-unreachable otherwise blocks. Downstream signals include simpler MIR switches and no validator complaints about patched targets.
