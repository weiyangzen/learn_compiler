# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/mbe/regression.rs

## Purpose

`regression.rs` is a broad macro-by-example regression suite containing real-world or issue-derived macro fixtures that are intentionally less minimized than unit tests. It protects rust-analyzer's declarative macro expansion against failures seen in standard library, winapi, cfg-if, proptest, quick-error, eager builtins, and reported issue cases.

## Important APIs and Data Structures

- Uses `crate::macro_expansion_tests::check` with `expect_test::expect!` snapshots.
- Major tests include `test_vec`, `ty_fragment_followed_by_expr`, `test_winapi_struct`, `test_int_base`, `test_generate_pattern_iterators`, `test_impl_fn_for_zst`, `test_impl_nonzero_fmt`, `test_cfg_if_items`, `test_cfg_if_main`, `test_proptest_arbitrary`, `test_old_ridl`, `test_quick_error`, `test_empty_repeat_vars_in_empty_repeat_vars`, `test_issue_2520`, `test_repeat_bad_var`, `test_issue_3861`, `test_no_space_after_semi_colon`, eager macro regressions, and `regression_16529`/`regression_18148`.
- Fixtures use macro fragments such as `expr`, `ty`, `meta`, `item`, `tt`, `ident`, optional repetitions, nested repetitions, `$crate`, and eager builtins like concat-style expansion.

## Control Flow

Every test provides a source fixture, invokes `check`, and compares the fully substituted expansion text to a snapshot. Some tests stage multi-level behavior manually by checking both a top-level macro and the macro it expands to, because the harness primarily replaces calls found in the original source file.

The control paths under stress include matcher selection, repetition binding, optional trailing separators, nested item emission, cfg-stripped item handling, malformed input recovery, and eager macro callbacks. Several fixtures deliberately leave unresolved or syntactically invalid pieces to verify that error rendering is stable instead of panicking.

## Dependencies

The file directly depends on `expect_test` and the macro expansion test harness. Indirect dependencies include the MBE matcher/transcriber, token-tree to syntax conversion, item-level name resolution, `$crate` handling, eager builtin macro expansion, and the parser's recovery behavior.

## Integration Points

This suite is a high-value integration surface between rust-analyzer's macro parser, name resolver, syntax bridge, and snapshot infrastructure. It complements smaller MBE tests by preserving behavior for real macro shapes copied from or inspired by external crates and the Rust standard library.

## Risks

Because many fixtures are large, snapshot diffs can be noisy and may hide the semantic cause of a regression. Tests may fail from formatting changes in `pretty_print_macro_expansion` even when expansion semantics are unchanged. Conversely, preserving a snapshot can mask a semantic mismatch with rustc if the expected output encodes an old rust-analyzer recovery behavior.

## Test and Build Signals

Run the filtered test target for `macro_expansion_tests::mbe::regression` in the `hir-def` crate. Passing results signal that large declarative macros expand without panics, recover from malformed inputs predictably, and keep real-world macro patterns usable for downstream IDE analysis.
