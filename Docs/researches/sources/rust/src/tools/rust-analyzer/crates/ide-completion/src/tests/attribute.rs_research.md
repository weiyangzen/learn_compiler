# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/attribute.rs

## Purpose

`tests/attribute.rs` verifies completion behavior in Rust attribute positions. It covers builtin attributes, proc macros, derive helpers, `cfg` keys/values, derive suggestions and imports, lint names, `repr` arguments, `macro_use`, unsafe attributes, item-specific attribute applicability, and regressions around invalid or string-literal contexts.

## Important APIs/Data Structures

- The module imports `check` and `check_edit` from `tests.rs`.
- Top-level tests cover derive helper attributes, proc macro paths, existing attributes, source-file/module/item contexts, invalid paths, and regressions.
- Nested modules group focused suites: `cfg`, `derive`, `lint`, `repr`, and `macro_use`.
- Fixtures use rust-analyzer multi-file annotations, minicore flags, proc-macro fixtures, and `expect_test` snapshots.

## Control Flow

Each test constructs a fixture with `$0`, calls `check` for expected completion lists or `check_edit` for expected insertion text, and compares output through the shared harness. The tests vary cursor position across outer attributes, inner attributes, qualified paths, attribute argument lists, string literals, comments, and derive/lint/repr subgrammars.

## Dependencies

This file depends on the test harness in `tests.rs`, `expect_test`, rust-analyzer fixture syntax, builtin/proc macro fixtures, and completion producers for attributes and attribute subcontexts.

## Integration Points

The suite is the main validation surface for the attribute completion subsystem. It also indirectly validates renderer behavior for macro kinds, import edits for derives, keyword/module path suggestions inside attributes, and edit application.

## Risks

- Attribute applicability is syntax- and target-specific; broad builtin lists can produce noisy expectation churn.
- Proc macro and derive helper fixtures depend on fixture configuration such as `crate_type = "proc-macro"` and `proc_macros:*`.
- Qualified vs unqualified contexts must not leak wrong lookup labels or imports.
- Tests assert empty completions in comments, invalid derive/repr syntax, and proc macro string literal contexts; regressions can surface as unwanted suggestions.
- The builtin macro regression ensures macros are not completed under the wrong attribute or macro kind.

## Test/Build Signals

The file itself is a large golden-test signal. High-value checks include derive helper visibility, proc macro qualification, `cfg` and `cfg_attr` key/value edits, derive flyimport edit insertion, lint namespace edits, repr duplicate filtering, `macro_use` exported-only filtering, and builtin macro kind exclusion.
