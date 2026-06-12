# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_filter_map.rs

## Purpose
Detects `filter_map` or `find_map` closures that only filter or only map and can be written with simpler iterator adapters.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. `Kind` distinguishes `FilterMap` and `FindMap`. Helper `check_expression` returns whether a closure body performs mapping and/or filtering.

## Control Flow
The check first verifies the receiver method belongs to `Iterator`. It analyzes the closure body and explicit `return` expressions for `Some`, `None`, and `then_some` patterns. If no filtering occurs it suggests map-like forms; if no mapping occurs and the input can be reused safely, it suggests filter/find forms.

## Dependencies
Uses iterator diagnostic resolution, mutation analysis, `clone_or_copy_needed` from local `utils`, option type helpers, HIR visitors, and language-item matching.

## Integration Points
Emits `UNNECESSARY_FILTER_MAP` or `UNNECESSARY_FIND_MAP` depending on `Kind`.

## Risks
Ownership and mutation of closure arguments are the main risks. The lint avoids filter rewrites when mutation or non-copy clone requirements could change behavior.

## Test/Build Signals
Tests should cover pure mapping, pure filtering, identity `Some(x)`, `then_some`, explicit returns, mutation, non-copy values, and both adapter kinds.
