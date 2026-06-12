# Research: sources/rust/compiler/rustc_borrowck/src/polonius/legacy/mod.rs

## Purpose
This file orchestrates fact generation for the legacy `-Zpolonius=legacy` datalog implementation. It gathers move/init, universal-region, placeholder, CFG, loan kill, loan invalidation, access, drop, and outlives subset facts.

## Important APIs/Data Structures
- `emit_facts` is the top-level fact generation entry point.
- `emit_move_facts` emits `path_is_var`, `child_path`, `path_assigned_at_base`, and `path_moved_at_base`.
- `emit_universal_region_facts` emits `universal_region`, `placeholder`, and `known_placeholder_subset`.
- `emit_drop_facts` records `drop_of_var_derefs_origin` facts during type checking.
- `emit_outlives_facts` emits `subset_base` over either a single midpoint or all points.
- Reexports expose `PoloniusLocationTable`, `PoloniusFacts`, and related types.

## Control Flow
`emit_facts` exits if no fact store exists. Otherwise it profiles fact generation and calls sub-emitters in sequence: moves, universal regions, loan kills/CFG, loan invalidations, access facts, and outlives facts. Move fact generation handles statement inits, argument inits at function entry, non-argument initial deinitialization, and move sites. Universal regions are represented both as origins and synthesized placeholder loans after the real borrow indices.

## Dependencies
The module depends on `BorrowSet`, `MoveData`, MIR body/local metadata, lowered placeholder-aware constraints, `UniversalRegionRelations`, and the legacy submodules. It also uses `either::Either` to emit single-point versus all-points subset facts.

## Integration Points
`nll.rs::compute_regions` calls this after placeholder lowering and before region solving. `type_check` may call `emit_drop_facts` while inspecting local types. `facts.rs` serializes the facts and `polonius_engine` consumes them when legacy analysis is requested.

## Risks
Fact emission order mostly should not matter semantically but does affect dump determinism. Placeholder loan indices are synthesized as `borrow_count + universal_region_idx`, so consumers must not confuse them with real borrow-set loans. `Locations::All` constraints expand over every point and can be large. Init handling around terminators with cleanup successors is delicate.

## Test/Build Signals
Legacy Polonius and `-Znll-facts` tests are primary. Tests involving arguments, partial moves, cleanup/unwind init paths, placeholders, and known outlives relations are especially relevant.
