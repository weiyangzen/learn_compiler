# Research: sources/rust/compiler/rustc_builtin_macros/src/proc_macro_harness.rs

## Purpose
This file scans proc-macro crates for exported proc macro functions and injects the compiler-recognized static declaration table used to expose them. It also rejects unsupported exports from `proc-macro` crate types and validates proc macro attribute placement.

## Important APIs/data structures
The exported entry point is `inject`. Internal structures include `ProcMacroDerive`, `ProcMacroDef`, `ProcMacro`, and the visitor `CollectProcMacros`. `mk_decls` builds a generated anonymous const containing `extern crate proc_macro` and a `#[rustc_proc_macro_decls] #[used] static _DECLS: &[ProcMacro]`.

## Control flow
`inject` creates an expansion context, walks the crate if proc macro declarations may exist, returns early for non-proc-macro or test crates, and appends generated declarations. `CollectProcMacros::visit_item` rejects macro exports, enforces only one proc-macro attribute per function, validates root/public placement, rejects proc-macro attributes in non-proc-macro crates, and records derive/attribute/bang macros. `mk_decls` declares each proc macro to the resolver and builds calls to `ProcMacro::custom_derive`, `ProcMacro::attr`, or `ProcMacro::bang`.

## Dependencies
The module depends on AST visitors, `rustc_attr_parsing::AttributeParser`, `rustc_hir::attrs::AttributeKind`, `rustc_expand` expansion context and fragments, resolver proc macro declarations, hygiene `AstPass::ProcMacroHarness`, and diagnostics from `crate::errors`.

## Integration points
This is invoked by compiler crate processing, not registered as a normal macro in `lib.rs`. It integrates with the resolver's proc macro registry through `declare_proc_macro`, with the proc macro bridge type `proc_macro::bridge::client::ProcMacro`, and with generated static attributes consumed by later compiler/linker stages.

## Risks
Proc macro export rules are language-facing and crate-type-sensitive. Root/public checks and duplicate-attribute errors must avoid false positives in test crates. The generated declaration table uses def-site hygiene and internal unstable features; span or hygiene mistakes can break const stability checks or name resolution.

## Test/build signals
Validation comes from proc-macro UI tests for invalid crate types, duplicate proc macro attributes, non-root/private functions, macro_rules exports, and successful derive/attribute/bang declarations. Bootstrap compilation checks the generated AST construction against current proc macro bridge APIs.
