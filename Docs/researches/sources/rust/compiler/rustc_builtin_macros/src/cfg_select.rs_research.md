# Research: sources/rust/compiler/rustc_builtin_macros/src/cfg_select.rs

## Purpose
Implements expansion for `cfg_select!`, selecting the first branch whose cfg predicate evaluates true while still parsing unselected branches for errors.

## Important APIs/Data Structures
- `expand_cfg_select` parses branches and chooses the first match.
- `CfgSelectResult` implements `MacResult` and defers parsing into the syntactic category requested by the caller.
- `tts_to_mac_result` converts a branch token stream to a concrete macro result.

## Control flow
The expander parses all cfg-select branches. It calls `pop_first_match`, evaluating each predicate with `attr::eval_config_entry`. If a branch matches, a `CfgSelectResult` stores selected tokens and remaining branches. When the parser asks for an expression, items, statements, type, or pattern, the `MacResult` implementation first parses unselected branches to emit their syntax errors, then returns the selected branch parse result. If no predicates match, it emits `CfgSelectNoMatches`.

## Dependencies
Uses `rustc_attr_parsing::parse_cfg_select`, `CfgSelectBranches`, `EvalConfigResult`, `rustc_expand::base::MacResult`, `ExpandResult::from_tts`, `smallvec`, and local diagnostics.

## Integration points
Works as a macro expander capable of producing many AST categories. It shares cfg evaluation with `cfg!` and attribute cfgs, and relies on macro parser callbacks to decide the expected output category.

## Risks
Skipping parse of unselected branches would hide errors. Parsing them before selected output must avoid changing selected semantics. Adding new `MacResult` categories would require forwarding updates. Branch ordering matters and must remain first-match behavior.

## Test/build signals
Tests should cover expression/item/type/pattern contexts, no-match diagnostics, errors in unselected branches, first-match behavior, and cfg evaluation under different target flags.
