# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/rc_buffer.rs

## Purpose
This helper warns on `Rc<T>` or `Arc<T>` where `T` is an owned mutable buffer type and a dynamically sized borrowed target would usually be better, such as `Rc<String>` to `Rc<str>`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, hir_ty, qpath, def_id) -> bool`. `match_buffer_type` maps `OsString`, `PathBuf`, `Vec<T>`, and `String` to `OsStr`, `Path`, `[T]`, and `str`.

## Control Flow
The helper first identifies whether the outer type is `Rc` or `Arc`. It extracts the first generic type and, if it is a recognized buffer, emits a verbose suggestion replacing the inner type argument with the borrowed form.

## Dependencies
It depends on diagnostic names for `Rc`, `Arc`, `Vec`, `OsString`, `PathBuf`, the `String` lang item, generic type extraction, snippets, and diagnostic applicability.

## Integration Points
The parent `Types` pass invokes this helper for path types when exported API changes are allowed.

## Risks
The lint is a restriction lint because `Rc<String>` or `Arc<Vec<T>>` may be deliberate when mutation before sharing is important. `Vec<T>` suggestions depend on snippet availability for the element type.

## Test/Build Signals
Tests should include `Rc` and `Arc`, all recognized buffer types, non-buffer inner types, public API suppression, and snippet/applicability behavior. Build risk is mostly diagnostic-name drift.
