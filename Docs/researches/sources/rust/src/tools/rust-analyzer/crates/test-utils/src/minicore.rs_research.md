# Research: sources/rust/src/tools/rust-analyzer/crates/test-utils/src/minicore.rs

## Purpose
This file is a large test fixture that provides a configurable miniature `core` crate for rust-analyzer tests that need lang items, built-in traits, prelude imports, macros, and common standard-library shapes without depending on the real `core`. Tests opt into pieces with `//- minicore: flag1, flag2`; the fixture uses `// region:<flag>` and `// endregion:<flag>` markers plus dependency comments in the header to let the test harness retain only requested regions and their prerequisites.

## Important APIs/Data Structures
The fixture defines module-level stand-ins for `core::marker`, `default`, `hash`, `cell`, `clone`, `convert`, `borrow`, `mem`, `ptr`, `ops`, `range`, `cmp`, `fmt`, `slice`, `option`, `result`, `pin`, `future`, `task`, `async_iter`, `iter`, `str`, `arch`, `macros`, `num`, and `error`. Important language-item data includes `Sized`, `Copy`, `Clone`, `Drop`, `Fn*`, `Option`, `Result`, `Pin`, `Future`, `Iterator`, range types, comparison traits, pointer metadata traits, and many built-in macro stubs such as `derive`, `include`, `concat`, `asm`, `column`, and `matches`. The final `prelude` module reexports selected fixture items for all Rust editions and is imported with `#[prelude_import]`.

## Control Flow
There is little runtime control flow; this is primarily declarative Rust source. The effective control flow is in the fixture-selection protocol: the header lists flags and dependencies, the harness includes requested regions, and the embedded prelude exposes selected names according to region comments. Within the fixture, some macro definitions expand to simple compiler-like expressions, trait impl macros generate primitive impls, and helper functions such as `mem::drop`, `mem::size_of`, and formatting methods provide minimal behavior needed for type checking and name resolution.

## Dependencies
The file depends on rustc internal attributes and lang-item names such as `#![rustc_coherence_is_core]`, `#![feature(lang_items)]`, `#[lang = "..."]`, `#[rustc_builtin_macro]`, `#[fundamental]`, and auto traits. It intentionally avoids external crate dependencies and instead models enough of `core` in-place for rust-analyzer fixture tests.

## Integration Points
The main integration point is the rust-analyzer test-utils minicore loader, which parses `//- minicore:` directives in tests and filters this source by region markers. Downstream tests rely on names and lang items matching the real compiler's expectations closely enough that hir, type inference, macro expansion, and diagnostics can run. The prelude import is especially important because most tests expect ordinary Rust names such as `Copy`, `Option`, `Result`, `Sized`, and `Iterator` to be in scope automatically.

## Risks
The fixture can drift from real `core` as language items, prelude exports, or built-in macro signatures change. Region dependency comments must stay accurate; a missing prerequisite can create confusing fixture failures. Because many items are skeletal, tests may accidentally pass against behavior that differs from real Rust, especially around formatting, pointer metadata, async traits, ranges, and built-in macros. The large number of rustc-private attributes also makes this file sensitive to compiler-internal renames.

## Test/Build Signals
The source is not a normal library target; its signal comes from rust-analyzer tests that request minicore regions. Good signals include tests that exercise each named flag, tests for region dependency expansion, and rust-analyzer fixture tests covering name resolution, type inference, macro expansion, lang items, preludes, async/future traits, and operator traits. Build failures usually appear as malformed fixture source after filtering or as missing lang/prelude items in test diagnostics.
