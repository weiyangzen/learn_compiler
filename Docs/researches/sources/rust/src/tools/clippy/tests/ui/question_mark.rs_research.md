# Research: sources/rust/src/tools/clippy/tests/ui/question_mark.rs
## Purpose
- This source is a focused Clippy UI coverage for `question_mark_used`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 13 expects `question_mark` near `if a.is_none() {`; line 59 expects `question_mark` near `if (self.opt).is_none() {`; line 64 expects `question_mark` near `if self.opt.is_none() {`; line 69 expects `question_mark` near `let _ = if self.opt.is_none() {`.

## Important APIs/Data Structures
- Primary lint surface: `question_mark_used`.
- Suppressed helper lints: `unnecessary_wraps`, `no_effect`, `needless_return`, `toplevel_ref_arg`, `manual_map`, `disallowed_names`, `collapsible_if`.
- Imports and external crates: `use std::sync::MutexGuard`.
- Defined functions, types, constants, or macros include `some_func`, `some_other_func`, `is_none`, `returns_something_similar_to_option`, `func`, `ref_func`, `mov_func_reuse`, `mov_func_no_use`, `if_let_ref_func`, `if_let_mov_func`, `f`, `func_returning_result`.
- Important APIs and operations exercised include `some_func`, `a.is_none`, `some_other_func`, `unreachable!`, `is_none`, `SeemsOption::Some`, `returns_something_similar_to_option`, `func`, `opt.is_none`, `ref_func`, `opt.clone`, `mov_func_reuse`, `mov_func_no_use`, `Vec::new`.

## Control Flow
- Uses Option/Result/Poll-style control flow with branches, matches, and early returns to validate simplification lints without changing semantics.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::sync::MutexGuard`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::sync::MutexGuard`.

## Risks
- MSRV-gated suggestions can regress if the minimum-version attributes or stabilization boundaries change.
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``question_mark_used``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 47 `//~` expectation marker(s) for `question_mark`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

