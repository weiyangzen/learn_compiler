# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/mod.rs

## Purpose

`macro_expansion_tests/mod.rs` is the shared integration-test harness for macro expansion with name resolution in `hir-def`. It exists because rust-analyzer cannot test macro expansion as pure syntax: macro expansion, name resolution, hygiene, proc macro registration, and body/source-map lookup are intertwined.

## Important APIs and Data Structures

- Declares submodules `builtin_derive_macro`, `builtin_fn_macro`, `mbe`, and `proc_macros`.
- Provides `check_errors` for collecting macro expansion errors and `check` for replacing macro calls with pretty-printed expansion text.
- `resolve_macro_call_id` locates the semantic `MacroCallId` for a syntax macro call by searching module scopes and expression bodies.
- `pretty_print_macro_expansion` renders expanded syntax with optional span or syntax-context annotations.
- `IdentityWhenValidProcMacroExpander` is an in-memory proc macro expander used by tests that need identity behavior only for syntactically valid macro items.

## Control Flow

`check` disables the builtin derive fast path, creates a `TestDB` with optional in-memory proc macros, computes the crate `DefMap`, finds source macro calls, resolves each to a `MacroCallId`, parses expansions, optionally records parse errors or syntax trees based on call-site comments, and applies reversed text edits to produce a snapshot string. It also appends derive/attribute macro output for declarations, modules, and impls whose sources originate in macro files.

`check_errors` computes the same def map but focuses on macro calls with expansion errors. It maps errors back to original source ranges, sorts them, and compares a compact diagnostic list.

## Dependencies

The harness depends on `expect_test`, `hir_expand`, `syntax`, `syntax_bridge`, `span`, `tt`, `test_fixture`, `itertools`, `stdx`, `Body::with_source_map`, `DefMap`, `ModuleSource`, and `TestDB`. It also touches the `nameres::ENABLE_BUILTIN_DERIVE_FAST_PATH` test gate.

## Integration Points

This is the central test bridge for macro behavior across `hir-def`, `hir-expand`, token-tree conversion, the parser, proc macro APIs, and body source maps. Test files under `macro_expansion_tests` rely on the exact conventions implemented here, including comments like `/*+errors*/`, `/*+tree*/`, `//+spans`, and `//+syntaxctxt`.

## Risks

The harness snapshots pretty-printed output, so formatting changes can affect many tests. `resolve_macro_call_id` must search both module-level macro invocations and body source maps; missing a new macro storage location would cause false "unable to find semantic macro call" failures. Temporarily disabling the builtin derive fast path must always be restored or unrelated tests can observe changed global test state.

## Test and Build Signals

Running the full `macro_expansion_tests` module in the `hir-def` crate is the main signal. The local tests `regression_20171` and `no_downmap` additionally check token-tree parsing robustness for quoted punctuation and expansion range mapping behavior for spans marked with `NO_DOWNMAP_ERASED_FILE_AST_ID_MARKER`.
