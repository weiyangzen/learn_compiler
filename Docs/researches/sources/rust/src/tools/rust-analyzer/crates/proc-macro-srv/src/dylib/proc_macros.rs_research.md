# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/dylib/proc_macros.rs

## Purpose

Wraps the rustc proc-macro registration table and invokes the matching macro client for derive, function-like, or attribute macro expansion.

## Important APIs and Data Structures

The key type is `ProcMacros([bridge::client::ProcMacro])`. Important methods are `expand` and `list_macros`, plus the conversion from bridge `PanicMessage` to crate `PanicMessage`.

## Control Flow

`expand` iterates registered macros, matches by name and kind, constructs the span backend server via `S::make_server`, and calls the bridge client's `run` method. Attribute macros receive parsed attributes plus the item body, while derive and bang macros receive only the macro body. If no macro matches, it returns a panic-style missing macro message.

## Dependencies

Depends on rustc proc-macro bridge client types, local `TokenStream`, `ProcMacroSrvSpan`, `ProcMacroClientHandle`, and `ProcMacroKind`.

## Integration Points

Called by `dylib::Expander` after a dynamic library has been loaded and its registrar symbol resolved. Its `list_macros` output feeds API/CLI macro discovery responses.

## Risks

Name matching is linear and kind-specific. Missing macros are represented as panic messages for protocol compatibility. The bridge ABI and `SAME_THREAD` behavior are rustc-internal contracts.

## Test and Build Signals

Covered by macro listing tests and expansion snapshots for derive, bang, attribute, panic, and missing macro cases.
