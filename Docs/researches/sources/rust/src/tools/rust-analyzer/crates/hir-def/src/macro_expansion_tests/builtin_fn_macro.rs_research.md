# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/builtin_fn_macro.rs

## Purpose
`builtin_fn_macro.rs` tests builtin fn-like macro expansion. It ensures rust-analyzer expands compiler-provided macros into stable synthetic output, preserves parse errors, and handles eager expansion where required.

## Important APIs and Data Structures
The file uses `expect_test::expect` and the shared `check` helper. Fixtures define `#[rustc_builtin_macro]` macro stubs or minicore capabilities. Covered macros include `column`, `line`, `file`, `stringify`, `env`, `option_env`, `asm`, `global_asm`, `naked_asm`, `assert`, `compile_error`, `format_args`, `include_bytes`, `concat`, `concat_bytes`, and `cfg_select`.

## Control Flow
Each test declares the builtin macro surface in a fixture, invokes it, and asserts the expanded source. Some tests mark calls with `/*+errors*/` to keep parse errors visible in output. Eager expansion is exercised by nested `concat!` and captured macro inputs. `cfg_select` tests item-position and expression-position selection plus malformed input diagnostics.

## Dependencies
The tests depend on the macro expansion harness, builtin fn-like expanders from `hir_expand`, parsing/pretty-printing of expanded syntax, cfg evaluation, and minicore definitions for panic/assert support.

## Integration Points
These tests validate `macro_call_as_call_id` and eager builtin integration in `lib.rs`, macro resolution from item scopes, token-tree parsing of macro input, and expansion-to-items/expressions/statements behavior. They also provide regression coverage for parser recovery inside builtin macro inputs.

## Risks
Builtin macro output is intentionally synthetic and may differ from rustc internals, so expectations must reflect rust-analyzer's chosen stable representation. Eager expansion can hide unresolved inner macros or produce partial results; tests assert how unresolved pieces are reported. Formatting and whitespace in `format_args`, asm, and concat output are brittle.

## Test/Build Signals
This file is the direct test signal for builtin fn-like macro expansion. Failures usually point to expander output changes, parser recovery changes, cfg behavior, or macro-call resolution changes.
