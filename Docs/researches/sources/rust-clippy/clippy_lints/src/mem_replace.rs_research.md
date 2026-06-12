# Research: sources/rust-clippy/clippy_lints/src/mem_replace.rs

## Purpose
Implements lints around `std::mem::replace` patterns that have clearer or safer alternatives: replacing an `Option` with `None` or `Some`, replacing with `Default::default`, and replacing with uninitialized values.

## Important APIs/Data Structures
Defines lint declarations and the `MemReplace` late lint pass. Core helpers include `check_replace_option_with_none`, `check_replace_option_with_some`, `check_replace_with_uninit`, and `check_replace_with_default`.

## Control Flow
`check_expr` looks for calls to `mem::replace(dest, src)`. It then runs targeted checks: `Option` plus `None` suggests `.take()`, `Option` plus `Some(value)` suggests `.replace(value)`, uninitialized sources suggest safer APIs or emit help, and default-equivalent sources suggest `mem::take`.

## Dependencies
Uses `clippy_utils` diagnostics, standard/core path detection, option helpers, default-equivalence/type helpers, snippets, and HIR path matching. Rustc HIR/type APIs identify function calls, destination/source types, and const contexts.

## Integration Points
This is its own lint pass rather than part of `matches/mod.rs`. It integrates with method/path utility code through `clippy_utils` and rustc `LateLintPass`.

## Risks
The lint must preserve const-context behavior and avoid suggesting APIs unavailable or semantically different for primitives/uninitialized values. Source snippets can be unsafe around macros.

## Test/Build Signals
Tests should cover `Option::take`, `Option::replace`, `mem::take`, `MaybeUninit` guidance, `std` versus `core`, const contexts, primitives, comments, and macro spans.
