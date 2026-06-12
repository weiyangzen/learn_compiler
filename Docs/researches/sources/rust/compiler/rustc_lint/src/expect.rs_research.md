# Research: sources/rust/compiler/rustc_lint/src/expect.rs

## Purpose

`expect.rs` implements query providers for lint expectations and checks for `#[expect(...)]` attributes that were never fulfilled by an emitted lint.

## Important APIs/Data Structures

The public entry point is `provide`, which installs `lint_expectations` and `check_expectations` into `rustc_middle::query::Providers`. It works with `LintExpectation`, `LintExpectationId`, `StableLintExpectationId`, and `FxHashSet` of fulfilled expectation identifiers. Diagnostics use `Expectation` and `ExpectationNote`.

## Control Flow

`lint_expectations` walks all HIR owners, reads shallow lint levels, and collects their expectations. `check_expectations` retrieves all expectations, steals fulfilled expectation ids from the diagnostic context, canonicalizes stable and unstable ids to `(AttrId, lint_index)`, and emits `UNFULFILLED_LINT_EXPECTATIONS` for any expected lint not fulfilled. An optional tool filter limits diagnostics to expectations for a specific lint tool.

## Dependencies

The file depends on HIR crate item queries, lint level query data from `rustc_middle`, session built-in lint `UNFULFILLED_LINT_EXPECTATIONS`, diagnostic-context fulfilled expectation storage, and `rustc_span::Symbol` for tool filtering.

## Integration Points

This module integrates with lint emission through expectation ids produced by lint level processing and fulfilled by diagnostic emission. It is installed as a query provider, so expectation validation is driven by rustc query execution rather than a normal lint pass callback.

## Risks

The canonicalization logic assumes fulfilled expectations have a concrete lint index. Stable ids are resolved through current HIR attributes, so attribute ordering and id stability matter. Incorrect filtering could either hide unfulfilled expectations or report expectations belonging to another tool.

## Test/Build Signals

Tests should cover fulfilled and unfulfilled `#[expect]`, expectations with reasons, tool-scoped expectations, multiple lints in one attribute, and incremental or query-repeat behavior where stable expectation ids are important.
