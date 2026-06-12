# Research: sources/rust/src/tools/clippy/clippy_lints/src/disallowed_names.rs

## Purpose
This module implements `DISALLOWED_NAMES`, a style lint that warns when local bindings use configured placeholder names such as `foo`.

## Important APIs/Data Structures
`DisallowedNames` stores `disallow: FxHashSet<Symbol>`, populated from `conf.disallowed_names` for fast binding-name lookup.

## Control Flow
`check_pat` matches binding patterns, rejects macro expansions, tests, and proc-macro identifiers, and emits when the binding symbol is in the configured disallowed set.

## Dependencies
It depends on Clippy config, HIR pattern matching, rustc symbols, `is_in_test`, proc-macro detection, and the standard Clippy diagnostic helper.

## Integration Points
This late lint is controlled entirely by configuration defaults and user overrides. It only inspects pattern bindings, so it naturally covers `let`, parameters, and pattern-bound names routed through HIR.

## Risks
The lint can be noisy if configuration includes common domain names, so test and macro exclusions reduce false positives. It does not analyze semantic quality of names beyond exact symbol membership.

## Test/Build Signals
Tests should cover configured names, non-configured names, tests being ignored, macro/proc-macro generated identifiers, function parameters, let bindings, and destructuring patterns.
