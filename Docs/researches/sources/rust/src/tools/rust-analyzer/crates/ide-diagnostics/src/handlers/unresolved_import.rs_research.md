# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unresolved_import.rs

## Purpose
This handler reports paths in `use` declarations that rust-analyzer cannot resolve.

## Important APIs/data structures
It consumes `hir::UnresolvedImport`, reports at `d.decl`, and emits rustc hard error `E0432`.

## Control flow
The handler directly creates a diagnostic with message `unresolved import`. It deliberately does not call `.stable()` because comments document known false-positive classes.

## Dependencies
The file depends on upstream import resolution and crate diagnostics only.

## Integration points
It is part of module/path diagnostics and interacts with unresolved-crate diagnostics to avoid duplicate or misleading reports.

## Risks
Known false-positive sources include `cfg_if!`-generated sysroot code, `core::arch` path attributes, and proc macro generated code. No fixes are provided.

## Test/build signals
Tests cover simple imports, nested use trees with precise subranges, grouped imports, and deduplication from unresolved crate scenarios.
