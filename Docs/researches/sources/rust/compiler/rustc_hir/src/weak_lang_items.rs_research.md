# Research: sources/rust/compiler/rustc_hir/src/weak_lang_items.rs

## Purpose
Defines the subset of lang items that are weak: crates may reference them before a final linked artifact provides the implementation.

## Important APIs/Data Structures
- Macro `weak_lang_items!` generates `WEAK_LANG_ITEMS`, `LangItem::is_weak`, and `LangItem::link_name`.
- Current weak items are `PanicImpl`, `EhPersonality`, and `EhCatchTypeinfo`.
- `link_name` maps weak lang items to the runtime symbols `rust_begin_unwind`, `rust_eh_personality`, and `rust_eh_catch_typeinfo`.

## Control Flow
The macro expands to a static slice and match expressions. `is_weak` checks whether `self` matches any listed item. `link_name` returns `Some(Symbol)` for weak items and `None` otherwise.

## Dependencies
Depends on `LangItem` from this crate and `rustc_span::{sym, Symbol}` for symbol names.

## Integration Points
Lang item collection and linking checks can use `WEAK_LANG_ITEMS` and `is_weak` to defer missing-item handling until a final artifact is built. Codegen/linking can use `link_name` for expected external symbols.

## Risks
The weak list must stay aligned with the main `LangItem` table. Incorrect link symbol names would cause link-time failures or missed diagnostics. Adding a weak item without updating collection/linking behavior could leave missing definitions undetected.

## Test/Build Signals
No direct tests. Panic runtime and exception-handling link tests provide indirect coverage.
