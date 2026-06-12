# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/attr_resolution.rs

## Purpose

`nameres/attr_resolution.rs` provides post-name-resolution helpers for resolving attributes to attribute or derive macro calls. It is used when an item already has enough name-resolution context to decide whether an attribute is inert, registered/builtin, or a macro that needs expansion.

## Important APIs and Data Structures

- `ResolvedAttr` distinguishes `Macro(MacroCallId)` from `Other`.
- `DefMap::resolve_attr_macro` resolves an attribute path in the attribute macro sub-namespace and builds a call id when the resolved macro is attribute-like.
- `DefMap::is_builtin_or_registered_attr` recognizes plain builtin attributes and registered tool attributes.
- `attr_macro_as_call_id` constructs `MacroCallKind::Attr` calls with censored attribute ids and optional token-tree arguments.
- `derive_macro_as_call_id` resolves a derive path, validates derive kind, and constructs `MacroCallKind::Derive`.

## Control Flow

Attribute resolution first rejects builtin or registered attributes as non-expanding. It then runs `resolve_path_fp_with_macro` in `ResolveMode::Other` with `MacroSubNs::Attr`, extracts a macro definition, verifies it is attribute-like, and creates a `MacroCallId` using the original item AST id and attribute input. Derive resolution is caller-driven: a resolver closure maps the derive path to `(MacroId, MacroDefId)`, and this helper validates `is_derive()` before creating the derive call id.

## Dependencies

The file depends on `hir_expand` macro ids, `MacroCallKind`, `Attr`, `AttrId`, `AttrInput`, inert builtin attribute lookup, `ModPath`, `PathKind`, syntax context, `AstIdWithPath`, `UnresolvedMacro`, `DefDatabase`, `BuiltinShadowMode`, `LocalDefMap`, `ResolveMode`, `DefMap`, and `MacroSubNs`.

## Integration Points

`collector.rs` uses these helpers while resolving item attributes and derives during fixed-point name resolution. `assoc.rs` uses `resolve_attr_macro` for associated items. The helpers centralize call-id construction so span mapping, attribute argument handling, and censored-attribute metadata remain consistent.

## Risks

`resolve_attr_macro` explicitly cannot handle items that allow derives because derive helper scope is not fully represented in `DefMap`. `MacroSubNs::Attr` is a hint, so callers still need macro-kind validation. Tool attributes are treated as inert even though real modules can theoretically shadow tool names, as noted by the local FIXME.

## Test and Build Signals

Proc macro expansion tests, derive helper tests, associated-item attribute macro tests, and diagnostics for unresolved attributes are the main signals. Passing tests should show builtin and registered attributes being skipped, attribute macros producing call ids with correct arguments, and invalid derive paths surfacing as `UnresolvedMacro`.
