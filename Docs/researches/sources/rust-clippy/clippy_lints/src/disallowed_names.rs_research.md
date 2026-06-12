# Research: sources/rust-clippy/clippy_lints/src/disallowed_names.rs

## Purpose
Implements `DISALLOWED_NAMES`, warning when local bindings use placeholder names configured in Clippy settings.

## Important APIs/Data Structures
`DisallowedNames` stores an `FxHashSet<Symbol>` built from `Conf::disallowed_names`. The main hook is `LateLintPass::check_pat` and it only inspects `PatKind::Binding`.

## Control Flow
For each binding pattern, the pass skips macro expansions, test contexts, and proc-macro-originated identifiers. If the interned symbol exists in the disallowed set, it emits a lint on the identifier span.

## Dependencies
Depends on `clippy_config::Conf`, `clippy_utils::{is_from_proc_macro, is_in_test}`, rustc HIR patterns, and `rustc_span::Symbol`.

## Integration Points
This pass is simple config plumbing: lint registration is static, but actual behavior is entirely defined by `Conf::disallowed_names`.

## Risks
The pattern hook catches parameter, let, and match bindings alike; that breadth is intended but can surprise users. Skipping tests and proc macros is important for noise control.

## Test/Build Signals
Tests should cover default and custom disallowed names, function parameters, local lets, match bindings, test modules, macro-generated bindings, and proc macro spans.
