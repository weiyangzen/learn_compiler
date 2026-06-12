# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/call_hierarchy.rs

## Purpose
This module implements call hierarchy navigation: locating the function at a position, finding callers of that function, and finding callees from a selected function/const/static body.

## Important APIs/Data Structures
- `CallItem` groups a callee/caller `NavigationTarget` with call-site `FileRange`s.
- `CallHierarchyConfig` controls test exclusion and fixture configuration.
- `call_hierarchy` delegates initial target selection to `goto_definition`.
- `incoming_calls` searches usages of a function and groups references by containing function.
- `outgoing_calls` scans callable expressions inside the current item body and groups their targets.
- `CallLocations` is an `FxIndexMap` accumulator preserving insertion order.

## Control Flow
Incoming flow classifies the name/name-ref at the cursor as a function definition, searches all usages, maps each reference back to its containing function through macro-aware ancestors, filters test functions when requested, and records both call-site and definition-site navigation targets. Outgoing flow picks an identifier token, descends into macros, finds the enclosing item body, resolves call and method-call expressions, filters tests, and records original ranges for grouped targets.

## Dependencies
The module depends on HIR semantics, `ide_db` definition classification and search references, token selection helpers, `goto_definition`, `TryToNav`, `NavigationTarget`, and fixture configs.

## Integration Points
The functions are crate-private implementation for public `Analysis` call-hierarchy methods. They integrate with editor call hierarchy protocols by returning navigation targets and occurrence ranges.

## Risks
Nested functions, macro expansions, reexports, tuple constructors, enum variants, and method resolution can all change grouping or ranges. Test exclusion must stop at the immediate containing function and avoid accidentally attributing calls to outer functions.

## Test/Build Signals
The in-file suite validates calls from refs and defs, duplicate calls in one caller, multiple callers, cross-file calls, outgoing function and method calls, tuple/variant calls, macros, nested functions, and `exclude_tests`. Focused signal: `cargo test -p ide call_hierarchy`.
