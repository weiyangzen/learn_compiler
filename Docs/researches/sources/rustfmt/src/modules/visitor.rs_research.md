# Research: sources/rustfmt/src/modules/visitor.rs

## Purpose
This file provides small AST visitors used by module resolution to find `mod` declarations inside `cfg_if!` and `cfg_match!` macro calls, plus an attribute visitor for extracting nested `path = "..."` values.

## Important APIs/Data Structures
`ModItem` wraps an extracted `ast::Item`. `CfgIfVisitor` and `CfgMatchVisitor` store a `ParseSess` and a vector of discovered module items. `PathVisitor` collects string values from `path` meta name-value attributes.

## Control Flow
The macro visitors override `visit_mac_call`, validate the macro path shape, then call `parse_cfg_if` or `parse_cfg_match`. Parsed items are converted to `ModItem`s and appended. Errors are logged with `tracing::debug` and do not abort traversal. `PathVisitor::visit_meta_name_value` records string literals whose meta item has name `path`.

## Dependencies
It depends on rustc AST visitors, symbols, rustfmt `MetaVisitor`, macro parsers in `parse::macros`, and `ParseSess`.

## Integration Points
`modules.rs` constructs these visitors when scanning normal AST items and macro-parsed items. `PathVisitor` supports discovery of modules referenced from nested attributes such as `cfg_attr`.

## Risks
Macro recognition is intentionally narrow: `cfg_if` checks the first segment, while `cfg_match` checks the last segment. Parse failures are debug-only, so unsupported macro syntax silently reduces module discovery. Windows rewrites `/` to `\` for path literals.

## Test/Build Signals
No unit tests are local. Useful signals include module resolution for `cfg_if!`, `std::cfg_match!`, imported `cfg_match!`, nested `cfg_attr(path = "...")`, and Windows path literal behavior.
