# Research: sources/rust-bindgen/bindgen/clang.rs

## Purpose
`clang.rs` is bindgen's higher-level Rust wrapper around `clang_sys`. It owns libclang resources, exposes safer cursor/type/token/comment/translation-unit abstractions, normalizes selected libclang quirks, and provides target, diagnostic, layout, and evaluation helpers used by parsing and IR construction.

## Important APIs/Data Structures
- `Attribute` describes Clang attributes recognized by name, cursor kind, and token kind.
- `Cursor` wraps `CXCursor` and exposes AST navigation, spelling, parents, references, template metadata, bitfield data, enum values, function/method properties, comments, tokens, and source locations.
- `Type` wraps `CXType` and exposes type kind, declarations, canonical types, layout, pointees, elements, template args, call conventions, and associated-type detection.
- `RawTokens`, `ClangToken`, and `ClangTokenIterator` own and iterate tokenized cursor ranges.
- `Index`, `TranslationUnit`, `FallbackTranslationUnit`, `Diagnostic`, and `UnsavedFile` manage libclang parse state and resource lifetimes.
- `SourceLocation`, `File`, `Comment`, `CommentChildrenIterator`, and `CommentAttributesIterator` wrap source and documentation metadata.
- `EvalResult`, `TargetInfo`, `ABIKind`, and `LayoutError` represent evaluated constants, target ABI facts, and layout failures.

## Control Flow
Parsing starts with an `Index`, then `TranslationUnit::parse()` converts Rust strings and unsaved files into C-compatible arguments and calls `clang_parseTranslationUnit`. Consumers obtain the root `Cursor`, traverse children via `visit()` or `visit_sorted()`, query cursor/type metadata, tokenize ranges, evaluate constants, and inspect diagnostics. Wrapper structs dispose libclang-owned resources in `Drop`. Fallback macro parsing creates a temporary translation unit and reparses it with unsaved contents. Target information is extracted from a translation unit and reduced to pointer width, triple, and Itanium-vs-MSVC ABI classification.

## Dependencies
- Directly depends on `clang_sys::*` for the C API.
- Depends on `BindgenContext` for target pointer-size workarounds and include-order bookkeeping.
- Uses `cexpr` for token conversion, `regex` plus `OnceLock` for associated-type spelling detection, and standard C string/pointer/slice APIs.
- Uses bindgen IR layout types when converting fallible Clang size/alignment data into internal `Layout`.

## Integration Points
- Parser and IR modules consume `Cursor` and `Type` as their primary view of Clang AST nodes and C/C++ types.
- Macro parsing consumes `cexpr_tokens()` and `EvalResult` for macro value extraction.
- Codegen and analysis depend on layout, bitfield widths, ABI, function signatures, and target pointer width surfaced here.
- Diagnostics and AST dump helpers support test and developer debugging workflows.

## Risks
- This file contains many unsafe libclang calls, so pointer lifetimes, null checks, and disposal order are critical.
- Several workarounds encode known libclang bugs or version behavior, such as reference layout, non-deductible `auto`, declaration handling before Clang 22, and evaluation limitations.
- `visit_sorted()` has source-order sorting disabled, leaving include-aware ordering code present but inactive.
- String conversions use lossy UTF-8 and C string assumptions, which can affect unusual source encodings or embedded NULs.

## Test/Build Signals
- Build requires compatible `clang_sys` symbols and the configured libclang feature set.
- Integration tests exercise this layer through header parsing, macro handling, layout tests, diagnostics, and libclang-version expectation directories.
- Runtime failures usually surface as missing translation units, diagnostics, layout errors, or generated-output diffs.
