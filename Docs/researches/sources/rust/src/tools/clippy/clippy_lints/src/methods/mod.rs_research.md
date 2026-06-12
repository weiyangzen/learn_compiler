# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/mod.rs

## Purpose
This file is the central module and lint-pass hub for Clippy's method-related lints. It declares the `methods` submodules, defines many `declare_clippy_lint!` entries, registers them in `impl_lint_pass!(Methods => [...])`, owns configuration state for the pass, and dispatches method-call, function-call, binary-expression, impl-item, and trait-item checks to specialized helper modules.

For this work item, the relevant declared/registered lints include `MUT_MUTEX_LOCK`, `NEEDLESS_AS_BYTES`, `NEEDLESS_CHARACTER_ITERATION`, `NEEDLESS_COLLECT`, `NEEDLESS_OPTION_AS_DEREF`, `NEEDLESS_OPTION_TAKE`, `NEW_RET_NO_SELF`, `NO_EFFECT_REPLACE`, `NONSENSICAL_OPEN_OPTIONS`, `OBFUSCATED_IF_ELSE`, `OK_EXPECT`, `OPTION_AS_REF_CLONED`, and `SUSPICIOUS_OPEN_OPTIONS`.

## Important APIs/Data Structures
- `Methods` stores pass configuration: MSRV, unwrap/expect allowances, allowed dotfiles, format-args storage, and resolved allow-list IDs for unwrap lints.
- `Methods::new` initializes the pass from `Conf`, including merging `DEFAULT_ALLOWED_DOTFILES`.
- `method_call` extracts `(method_name, receiver, args, method_span, call_span)` from `ExprKind::MethodCall` and filters out receivers/arguments from macro expansion.
- `LateLintPass` methods drive the pass: `check_crate`, `check_expr`, `check_impl_item`, and `check_trait_item`.
- `check_methods` is the large dispatcher keyed by `(Symbol, args)` for method calls.
- `BinaryExprInfo` and `lint_binary_expr_with_method_call` support binary-expression lints for method-chain comparisons.

## Control Flow
`check_expr` ignores expressions from expansion, then routes normal calls, method calls, and selected binary operators. Method calls go through `check_methods`, which first uses `method_call` to reject receiver/argument macro expansion, then matches the current method symbol and argument arity.

The work-item helpers are invoked at these dispatch points: `.all`/`.any` call `needless_character_iteration`; `.as_deref`/`.as_deref_mut` call `needless_option_as_deref`; `.cloned` after `.as_ref`/`.as_mut` calls `option_as_ref_cloned`; iterator `.collect` calls `needless_collect`; `.expect` after `.ok` calls `ok_expect`; `.is_empty`/`.len` after `.as_bytes` or `.bytes` call `needless_as_bytes`; `.lock` calls `mut_mutex_lock`; `.open` calls `open_options`; `.replace`/`.replacen` call `no_effect_replace`; zero-argument `.take` calls `needless_option_take`; and `.unwrap_or*` after `.then`/`.then_some` calls `obfuscated_if_else`.

`check_impl_item` and `check_trait_item` separately invoke `new_ret_no_self` after filtering external macros and after the pass has derived self type and trait-implementation context.

## Dependencies
The file depends heavily on `rustc_hir` expression/item structures, `rustc_lint::LateContext`, `rustc_middle::ty`, `rustc_span::Symbol/Span`, Clippy configuration, MSRV helpers, diagnostic symbols, and many sibling lint modules. Its dispatch logic also depends on `clippy_utils` helpers such as `ConstEvalCtxt`, `FormatArgsStorage`, `contains_return`, `iter_input_pats`, `peel_blocks`, and `sym`.

## Integration Points
This file is the integration point for all listed helper modules. A helper usually exposes a `check` function with the already-matched receiver, arguments, and spans. The central dispatcher controls which helpers see macro-expanded calls and which helpers receive only sanitized `method_call` inputs. `NEW_RET_NO_SELF` integrates through item callbacks rather than method-call dispatch.

## Risks
Because `check_methods` is a dense symbol/arity dispatcher, new branches can conflict with existing branches or accidentally suppress follow-up checks via early returns. `method_call` macro filtering is important for suggestion correctness; bypassing it changes lint behavior on expanded code. `mod.rs` also couples lint registration to declaration names, so missing a lint in `impl_lint_pass!` prevents diagnostics even if a helper is called.

## Test/Build Signals
Build signals are normal Clippy/rustc lint-pass compilation: unresolved module names, symbols, or lint constants fail at compile time. Behavioral tests would be Clippy UI tests that exercise each method pattern and verify diagnostics/suggestions. For the listed files, especially important signals are that `NEEDLESS_COLLECT`, `OPEN_OPTIONS`, and `OBFUSCATED_IF_ELSE` suggestions still compile or remain marked with the correct applicability.

