# Research: sources/rust/src/tools/rustfmt/src/modules/visitor.rs

## Purpose
This file provides visitors that extract module declarations from macro calls and a metadata visitor that extracts `path = "...rs"` attribute values.

## Important APIs/data structures
`ModItem` wraps an extracted `ast::Item`. `CfgIfVisitor` and `CfgMatchVisitor` collect module items parsed from macro invocations. `PathVisitor` collects string values from `path` name-value metadata.

## Control flow
The macro visitors implement `rustc_ast::visit::Visitor` and intercept `visit_mac_call`. Each checks the macro path shape, calls the corresponding parser, logs parse failures, and appends parsed module items. `PathVisitor::visit_meta_name_value` records string-valued `path` metadata.

## Dependencies
The file depends on `parse_cfg_if`, `parse_cfg_match`, `ParseSess`, `MetaVisitor`, rustc AST visitor traits, and `sym::path`.

## Integration points
`modules.rs` uses these visitors while resolving modules from AST items and attributes. The visitors bridge macro syntax back into ordinary `ast::ItemKind::Mod` handling.

## Risks
Macro path matching is intentionally narrow: `cfg_if` checks the first segment and `cfg_match` checks the last. Parse failures are logged at debug level and otherwise ignored, so unsupported macro forms can silently omit modules.

## Test/build signals
Tests should cover imported and qualified `cfg_if!`/`cfg_match!`, malformed macro bodies, path attributes under `cfg_attr`, and Windows path separator normalization.
