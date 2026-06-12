# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/fn_param.rs

## Purpose
This file tests completions while editing function, method, trait, impl, and closure parameter lists. It verifies parameter-name suggestions derived from nearby functions, locals, patterns, self parameters, attributes, and trigger characters.

## Important APIs/data structures
The tests import `expect_test::expect` and use `crate::tests::{check, check_with_trigger_character}`. The fixtures exercise Rust AST parameter patterns, attributes on parameters, `self` receivers, impl/trait item contexts, local functions, closures, and pattern parameters. Snapshot entries include parameter snippets and local-variable suggestions.

## Control flow
Each test places `$0` inside a parameter list or partial parameter name. The harness computes completions and compares the rendered candidates. Trigger-character tests pass `Some('(')` to simulate editor invocation immediately after opening a parameter list. Other tests validate whether a completion inserts a bare name, a `name: Type` pair, or suppresses suggestions in nested pattern positions.

## Dependencies
The file depends on the completion test harness, parser recovery for incomplete parameter syntax, semantic lookup of sibling function signatures, local scope discovery, and snippet formatting. It also relies on AST classification that distinguishes simple ident parameters from tuple/record/destructuring patterns.

## Integration points
Parameter completion integrates with user-facing signature authoring: suggesting names from similar functions, avoiding duplicates, allowing locals in nested functions or closures, and preserving attributes. It touches completion context analysis for `NameKind::IdentPat`-like positions and insertion logic for parameter snippets.

## Risks
False positives in nested patterns can produce invalid edits, while false negatives make parameter suggestions disappear in common cases. Attribute handling and `self` receiver placement are fragile because they rely on correct AST recovery around partially typed parameter lists. Ranking can also regress when local variables and inferred parameter snippets compete.

## Test/build signals
The test module itself is the signal. Important cases include `only_param`, `last_param`, `first_param`, `repeated_param_name`, `trigger_by_l_paren`, impl/trait `after_self` cases, `local_fn_shows_locals_for_params`, `closure_shows_locals_for_params`, and the suppression tests for pattern parameters.
