# Research: sources/rust/src/tools/clippy/tests/ui/return_and_then.rs
## Purpose
- This source is a focused Clippy UI coverage for `return_and_then`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 7 expects `return_and_then` near `opt.and_then(|n| {`; line 16 expects `return_and_then` near `opt.and_then(|n| test_opt_block(Some(n)))`; line 21 expects `return_and_then` near `gen_option(1).and_then(|n| test_opt_block(Some(n)))`; line 26 expects `return_and_then` near `opt.and_then(|n| if n > 1 { Ok(n + 1) } else { Err(n) })`.

## Important APIs/Data Structures
- Primary lint surface: `return_and_then`.
- Suppressed helper lints: `manual_filter`.
- Imports and external crates: `use std::path::Path`.
- Defined functions, types, constants, or macros include `main`, `test_opt_block`, `test_opt_func`, `test_call_chain`, `test_res_block`, `test_res_func`, `test_ref_only`, `test_tmp_only`, `test_tmp_ref`, `test_unconsumed_tmp`, `in_closure`, `with_return`.
- Important APIs and operations exercised include `main`, `test_opt_block`, `opt.and_then`, `test_opt_func`, `test_call_chain`, `gen_option`, `and_then`, `test_res_block`, `test_res_func`, `test_ref_only`, `x.len`, `test_tmp_only`, `return_and_then`, `a.len`.

## Control Flow
- Top-level flow is organized around ``test_opt_block`, `test_opt_func`, `test_call_chain`, `test_res_block`, `test_res_func`, `test_ref_only`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::path::Path`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::path::Path`.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``return_and_then``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 17 `//~` expectation marker(s) for `return_and_then`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

