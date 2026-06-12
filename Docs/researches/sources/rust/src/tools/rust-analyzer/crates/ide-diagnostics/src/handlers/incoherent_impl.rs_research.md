# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/incoherent_impl.rs

## Purpose
This handler reports inherent impls for foreign types.

## Important APIs/Data Structures
`incoherent_impl` consumes `hir::IncoherentImpl` and emits stable rustc hard error `E0210`.

## Control Flow
The handler uses `adjusted_display_range` to highlight from the start of the `impl` node through the end of the self type. It then constructs the fixed message `cannot define inherent impl for foreign type`.

## Dependencies
It depends on `hir::InFile`, syntax `AstNode` and `TextRange`, and diagnostic range helpers.

## Integration Points
HIR performs coherence validation and handles rustc internal attributes. This file maps that result to a precise source range for IDE display.

## Risks
The range closure assumes the impl node has a self type. Internal attributes such as `rustc_allow_incoherent_impl` and `rustc_has_incoherent_inherent_impls` affect whether HIR emits this diagnostic.

## Test/Build Signals
Tests cover primitive inherent impls, allowed primitive methods with `rustc_allow_incoherent_impl`, and combinations of foreign structs with rustc incoherence attributes.
