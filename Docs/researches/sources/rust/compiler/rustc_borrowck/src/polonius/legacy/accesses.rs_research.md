# Research: sources/rust/compiler/rustc_borrowck/src/polonius/legacy/accesses.rs

## Purpose
This file emits legacy Polonius access facts for variable definitions, uses, drops, path accesses, and free regions dereferenced by variable use. These facts feed the external/legacy datalog-style Polonius engine.

## Important APIs/Data Structures
- `emit_access_facts` is the module entry point.
- `AccessFactsExtractor` is a MIR visitor that records point-wise access facts.
- `PoloniusFacts` receives `var_defined_at`, `var_used_at`, `var_dropped_at`, `path_accessed_at_base`, and `use_of_var_derefs_origin`.
- `MoveData::rev_lookup` maps MIR places to move paths for path-access facts.

## Control Flow
`emit_access_facts` visits the body, then iterates all local declarations and records each free region in the local’s type as a `use_of_var_derefs_origin` fact. The visitor categorizes each local visit through `def_use::categorize`; definitions, uses, and drops are emitted at the location midpoint. For non-mutating uses and borrow uses of places, it looks up an exact or parent move path and emits a `path_accessed_at_base` fact when one exists.

## Dependencies
The file depends on MIR visitor APIs, `def_use`, `MoveData`, `PoloniusLocationTable`, `UniversalRegions`, `TyCtxt::for_each_free_region`, and the fact type definitions in `legacy/facts.rs`.

## Integration Points
`polonius/legacy/mod.rs::emit_facts` calls this after move, universal-region, kill, and invalidation facts. MIR type checking emits related liveness/type facts elsewhere, so these access facts are one part of the complete legacy Polonius input.

## Risks
Facts are tied to midpoint indexing, which must match other legacy fact emitters. If `def_use::categorize` changes or MIR introduces new access contexts, emitted facts may drift from actual borrowck behavior. Parent move-path lookup intentionally emits coarser path facts; missing move paths suppress path access facts.

## Test/Build Signals
Legacy Polonius fact dump tests and `-Znll-facts` comparisons should catch fact format/count changes. Build signals include MIR visitor API changes or new `PlaceContext` variants affecting exhaustiveness through dependent categorization logic.
