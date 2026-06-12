# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/runnables.rs

## Purpose

This file implements rust-analyzer IDE support for discovering runnable targets in a file and for finding tests related to a symbol at the cursor. It turns semantic definitions into `Runnable` records for binaries, tests, benches, module-level test runs, doctests, and snapshot-test update commands.

## Important APIs/data structures

- `Runnable` is the exported result shape: it carries UI title behavior, a `NavigationTarget`, `RunnableKind`, optional `CfgExpr`, and `UpdateTest` metadata.
- `RunnableKind` distinguishes `TestMod`, `Test`, `Bench`, `DocTest`, and `Bin`; `TestId` stores either a display name or canonical path.
- `runnables(db, file_id)` is the main file-level discovery entry point.
- `related_tests(db, position, search_scope)` finds test runnables that reference the definition at a position.
- `runnable_fn`, `runnable_mod`, and `runnable_impl` convert HIR functions, modules, and impls into runnable records.
- `UpdateTest` detects `expect_test`, `insta`, and `snapbox` macro usage and exposes a UI label plus environment variables.

## Control flow

`runnables` creates a `Semantics` context, visits definitions in the file, and tries module/function/impl-specific runnable construction. It separately tracks runnables originating in macro expansions so generated runnables can be named only when needed. It also adds outline-module runnables for module source files, appends macro expansion results, then sorts with `cmp_runnables`.

`related_tests` resolves definitions at the cursor with `references::find_defs`, searches usages, walks from each reference to an enclosing function, and either accepts direct test functions or recursively searches within a test-like parent module. Module test runnables are only emitted when a module contains a test function or multiple test submodules, which avoids noisy parent runners.

Doctest discovery flows through `module_def_doctest`, `runnable_impl`, and `has_runnable_doc_test`. The code scans Rustdoc fenced blocks and treats only runnable Rust-ish fences as doctests.

## Dependencies

The implementation depends on HIR semantic APIs (`Semantics`, `Definition`, `HasAttrs`, crate/edition/path APIs), syntax AST casts, search scopes/usages, navigation conversion, and helper functions from assists and reference search. It uses `FxIndexMap`/`FxIndexSet` for deterministic collection, `itertools` for path joins, `OnceLock` for snapshot macro path tables, and small fixed-capacity containers for update-test environment entries.

## Integration points

The produced `Runnable` values feed IDE run actions and related-test peek actions. `NavigationTarget` ties each runnable back to source ranges and editor UI. `cfg` is preserved so clients can pass feature/cfg context to test execution. `UpdateTest::env` maps detected snapshot frameworks to process environment variables consumed by external test runners.

## Risks

Macro-expanded runnables require careful call-site mapping; missing or duplicated names can confuse UI selection. Doctest runnable detection is a text scan over doc fences and may lag Rustdoc behavior for new attributes. Related-test discovery is usage-search based and includes a FIXME noting it still goes through `references::find_defs`; search scope and macro ancestry can affect both precision and cost. Snapshot macro detection resolves absolute two-segment paths, so aliases or re-exports may be missed.

## Test/build signals

This file contains a large in-file `#[cfg(test)]` module. The tests cover ordinary runnables, doctests in items and impls, cfg-gated tests, module runners, macro-generated tests, related-test lookup, raw identifiers, and snapshot update labeling. Build correctness also depends on the generated `UpmapFromRaFixture`/fixture support used by the test helpers.
