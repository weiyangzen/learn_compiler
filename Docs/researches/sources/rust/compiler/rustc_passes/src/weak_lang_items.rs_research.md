# Research: sources/rust/compiler/rustc_passes/src/weak_lang_items.rs

## Purpose
This file validates weak lang items. Weak lang items are required only when used or when a target/output kind needs them, such as panic handlers and exception-handling personalities.

## Important APIs/data structures
`check_crate` is called from lang item collection with mutable `LanguageItems`. `WeakLangItemVisitor` scans AST foreign items for weak lang item declarations. `verify` checks accumulated missing weak lang items against dependencies and output crate types.

## Control flow
`check_crate` preemptively marks `EhPersonality` missing if absent, and marks `EhCatchTypeinfo` missing for Emscripten without wasm EH support. It then visits the AST crate. For each foreign item with a lang attribute, the visitor accepts known weak lang items not already defined and appends them to `items.missing`; unknown or non-weak extern lang items emit `UnknownExternLangItem`. `verify` skips pure rlib outputs. For final artifacts, it merges missing lang items from dependencies and emits `MissingPanicHandler`, `PanicUnwindWithoutStd`, or generic `MissingLangItem` when a required weak item remains undefined.

## Dependencies
The file depends on AST visiting, HIR lang item definitions, `WEAK_LANG_ITEMS`, target OS configuration, crate type configuration, `required(tcx, item)`, `lang_items::extract_ast`, and diagnostics from `errors.rs`.

## Integration points
`lang_items.rs` invokes `weak_lang_items::check_crate` after collecting strong local and upstream lang items. The resulting `LanguageItems` carries `missing` entries used by this file and by downstream crates through metadata.

## Risks
The verification is output-sensitive: rlibs can defer missing weak items, while executables and other final artifacts cannot. Target-specific Emscripten behavior can change requirements. Treating non-weak extern lang items as unknown must stay aligned with lang item definitions.

## Test/build signals
Tests should cover no-std binaries without panic handlers, panic unwind without std, weak extern declarations, dependency-propagated missing items, rlib deferral, and Emscripten EH conditions. Build signal is correct weak item behavior during core/std and no-std target builds.
