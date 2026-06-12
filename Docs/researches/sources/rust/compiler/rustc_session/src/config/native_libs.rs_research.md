# Research: sources/rust/compiler/rustc_session/src/config/native_libs.rs

## Purpose

This module parses the `-l` command-line option for linking native libraries. It handles library kind, modifiers, name, and optional rename syntax.

## Important APIs/Data Structures

`parse_native_libs` maps all `-l` matches to `NativeLib` values. `ParseNativeLibCx` carries early diagnostics plus unstable option and nightly state. `NativeLibParts` is the split representation of `[KIND[:MODIFIERS]=]NAME[:NEW_NAME]`.

Supported kinds include `static`, `dylib`, `framework`, and unstable `link-arg`. Supported modifiers include `bundle`, `verbatim`, `whole-archive`, `as-needed`, and `export-symbols`, with kind-specific compatibility rules.

## Control Flow

`parse_native_libs` builds a context, iterates `matches.opt_strs("l")`, and calls `parse_native_lib`. `parse_native_lib` uses `split_native_lib_value`, converts kind text to `NativeLibKind`, creates a provisional `NativeLib`, applies comma-separated modifiers, and rejects an empty library name.

`parse_and_apply_modifier` requires a leading `+` or `-`, maps it to `Some(true)` or `Some(false)`, rejects duplicate modifiers, checks compatibility with the current native library kind, and gates unstable values through `on_unstable_value`.

## Dependencies

The module depends on `rustc_feature::UnstableFeatures`, `rustc_hir::attrs::NativeLibKind`, `EarlyDiagCtxt`, `UnstableOptions`, `getopts`, and `crate::utils::NativeLib`.

## Integration Points

`config.rs::build_session_options` calls `parse_native_libs` after codegen and target option parsing. The resulting `Options.libs` list feeds later linking and metadata processing.

## Risks

The syntax is compact and colon/equal splitting is intentionally permissive before validation, so changes can affect backward compatibility. Modifier compatibility must stay aligned with linker behavior and attribute parsing in other crates. Unstable gating must distinguish nightly without `-Z unstable-options` from stable compilers.

## Test/Build Signals

`config/native_libs/tests.rs` unit-tests `split_native_lib_value` over ordinary and edge-case strings. Full semantic parsing is mainly covered by command-line/UI tests elsewhere.
