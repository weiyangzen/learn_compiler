# Research: sources/rust/compiler/rustc_hir/src/diagnostic_items.rs

## Purpose

This file defines the storage structure for diagnostic items: named compiler-recognized items used by diagnostics and other compiler logic to refer to important definitions by symbolic names.

## Important APIs/Data Structures

`DiagnosticItems` is a `Debug`, `Default`, `StableHash` struct with two maps. `id_to_name: DefIdMap<Symbol>` maps definitions to diagnostic item names and is ignored for stable hashing. `name_to_id: FxIndexMap<Symbol, DefId>` maps diagnostic names back to definitions and participates in stable hashing.

## Control Flow

There are no methods in this file. It is a pure data container. Population, duplicate checking, and lookup behavior are handled by users outside this file.

## Dependencies

It depends on `FxIndexMap`, `StableHash`, `Symbol`, `DefIdMap`, and local `crate::def_id::DefId`.

## Integration Points

The structure is intended to be filled from attributes such as `AttributeKind::RustcDiagnosticItem`. Other compiler components can use `name_to_id` for canonical lookups by diagnostic item symbol and `id_to_name` for reverse reporting/debugging.

## Risks

Because `id_to_name` is ignored for stable hashing, callers must treat `name_to_id` as the authoritative stable content. Any mutation that leaves the two maps inconsistent can cause confusing lookup or reporting behavior. `FxIndexMap` preserves insertion order, which may matter for stable hashing or diagnostics if population order changes.

## Test/Build Signals

Builds validate the derives and type aliases. Behavioral coverage should come from diagnostic item collection and lookup tests, especially duplicate names, missing names, cross-crate visibility, and stable-hash behavior.
