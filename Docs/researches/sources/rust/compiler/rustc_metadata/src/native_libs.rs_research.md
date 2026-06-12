# Research: sources/rust/compiler/rustc_metadata/src/native_libs.rs

## Purpose

This module finds native static/dynamic libraries and collects `#[link]` plus command-line native library directives into `NativeLib` records for linking and metadata.

## Important APIs/data structures

`NativeLibSearchFallback` describes linker fallback directories such as self-contained libraries and Apple SDK roots. `walk_native_lib_search_dirs` enumerates native and framework search directories. `try_find_native_static_library`, `try_find_native_dynamic_library`, and `find_native_static_library` locate native library files.

`collect(tcx, LocalCrate)` returns all relevant `NativeLib`s. `Collector` processes foreign modules and command-line libraries. `build_dll_import` constructs raw-dylib `DllImport` records with calling convention, import name, symbol type, and size.

## Control flow

Search first walks user `-L native` and framework paths, then optional fallback sysroot/self-contained directories. Static/dynamic lookup tries platform naming conventions, with extra Windows import-library variants.

Collection processes foreign modules when link directives are enabled, reading `#[link]` attributes, validating `#[link_ordinal]`, finding bundled static libraries when requested, and collecting raw-dylib imports. Command-line `-l` entries are then validated for framework platform support and rename consistency, used to update matching existing libraries, or appended as new libraries.

Raw-dylib import generation validates ABI support, maps x86 and non-x86 ABIs to PE calling conventions, handles ordinal imports, validates ELF raw-dylib symbol names, classifies functions/statics/thread-locals, and computes static symbol sizes.

## Dependencies

The module uses `TyCtxt`, HIR attributes, native library kinds, `Session`, target specs, ABI/layout queries, `ForeignModule`, `NativeLib`, `DllImport`, `PathKind`, and diagnostics from `errors.rs`.

## Integration points

`foreign_modules::collect` supplies foreign module data. Linker command construction consumes collected `NativeLib`s. Metadata encoding records native library requirements for downstream crates.

## Risks

Search path fallback differs from linker behavior in some cases, so rustc-side lookup can disagree with the linker. Command-line overrides of libraries with modifiers are intentionally restricted. Raw-dylib ABI and symbol-size logic is target-sensitive and can emit fatal diagnostics. Bundled library lookup only happens for specific crate types and modifier conditions.

## Test/build signals

Run-make and UI tests for `#[link]`, `-l`, framework errors, raw-dylib imports, `link_ordinal`, bundled static libraries, and Windows calling conventions are important. Cross-target testing is valuable because path formats and ABI rules vary by platform.
