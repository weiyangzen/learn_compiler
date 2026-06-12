# Research: sources/rust/compiler/rustc_attr_parsing/src/early_parsed.rs

## Purpose
This file bridges attributes parsed before HIR lowering into final HIR attributes. It currently handles `cfg_trace` and `cfg_attr_trace`, merging multiple early parsed syntactic attributes into at most one semantic attribute of each kind.

## Important APIs/Data Structures
- `EARLY_PARSED_ATTRIBUTES` lists paths recognized as early-parsed: `cfg_trace` and `cfg_attr_trace`.
- `EarlyParsedState` stores accumulated `cfg_trace` entries and a boolean recording `cfg_attr_trace` presence.
- `accept_early_parsed_attribute` receives an `EarlyParsedAttribute`, lowers spans, and updates state.
- `finalize_early_parsed_attributes` appends `AttributeKind::CfgTrace` and/or `AttributeKind::CfgAttrTrace` to the output list.

## Control Flow
`interface.rs` detects `AttrItemKind::Parsed` and calls `accept_early_parsed_attribute`, skipping normal parser dispatch. `CfgTrace` payloads are cloned, span-lowered, and accumulated with the outer attribute span. `CfgAttrTrace` discards its original arguments and records only presence. Finalization happens after the attribute scan and before parser finalizers.

## Dependencies
The file depends on `rustc_ast::EarlyParsedAttribute`, `CfgEntry`, `rustc_hir::Attribute`, `AttributeKind`, spans, symbols, and `ThinVec`.

## Integration Points
`AttributeParser::is_parsed_attribute` includes `EARLY_PARSED_ATTRIBUTES` so the rest of the compiler can treat these paths as handled. The final HIR attributes produced here integrate with downstream consumers through `rustc_hir::attrs::AttributeKind`.

## Risks
The implementation is explicitly narrow and marked as needing a more extensible design if more early-parsed attributes are added. `cfg_attr_trace` loses argument detail by design, so any future consumer needing those arguments would require a representation change.

## Test/Build Signals
Relevant tests are compiler tests that use `cfg_trace`/`cfg_attr_trace` before full HIR lowering and check span-sensitive diagnostics. Build failures would likely surface through `interface.rs` and HIR attribute construction.
