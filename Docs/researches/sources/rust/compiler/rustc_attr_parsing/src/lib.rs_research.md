# Research: sources/rust/compiler/rustc_attr_parsing/src/lib.rs

## Purpose
This crate root documents and exports the centralized attribute parsing architecture for rustc. It separates raw syntactic attributes from semantic HIR attribute data and organizes built-in inert attribute parsing into a dedicated crate.

## Important APIs/Data Structures
- Public exports include `AttributeParser`, `EmitAttribute`, `AttributeSafety`, `OmitDoc`, `ShouldEmit`, `ParsedDescription`, parser recovery, and selected cfg parsing helpers.
- Modules include `attributes`, `context`, `interface`, `parser`, `early_parsed`, `errors`, `safety`, `session_diagnostics`, `target_checking`, and `validate_attr`.
- Crate features include `decl_macro`, `iter_intersperse`, and `try_blocks`, with a recursion limit of 256.

## Control Flow
The crate-level documentation explains the high-level flow: syntactic attributes are parsed into semantic markers; multiple syntactic attributes may combine into one `AttributeKind`; repeated compatible attributes can be merged; early parsing is available through limited entry points before HIR exists.

## Dependencies
The crate links to rustc AST/HIR/session/parser infrastructure through its modules. It re-exports cfg parsing from `attributes::cfg`, parser recovery from `rustc_parse`, and semantic parser entry points from `interface.rs`.

## Integration Points
Consumers use this crate rather than directly inspecting `ast::Attribute` for built-in inert attributes. HIR lowering is the primary integration point, while early parsing supports feature, cfg, and macro contexts that need parsed data before full lowering.

## Risks
The public architecture is mid-migration from older scattered parsing, so duplicated validation still exists in `validate_attr.rs` and comments mention planned separation into validation. Re-export choices define the crate's external surface and can create compatibility constraints for other compiler crates.

## Test/Build Signals
Successful crate compilation validates module wiring and public exports. Integration tests are mostly rustc UI suites for attributes, cfg parsing, HIR lowering, and migration regressions from the older attribute handling path.
