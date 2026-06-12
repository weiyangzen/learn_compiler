# Research: sources/rust/library/compiler-builtins/crates/musl-math-sys/build.rs

## Purpose

This build script compiles musl's math implementation into a local static library with every exported symbol renamed under a `musl_` prefix.

## Important APIs/Data Structures

`Config` captures Cargo target and path settings. `MULTIPLE_SYMBOLS` lists musl source files that define more than one symbol. Main helpers are `build_musl_math`, `find_math_source`, and `validate_archive_symbols`.

## Control Flow

`main` builds a config and skips unsupported MSVC, wasm, and thumb-mode targets. `build_musl_math` generates musl `alltypes.h` via sed, configures `cc::Build` with freestanding include paths and patches, adds sources from `find_math_source`, defines preprocessor renames, compiles objects, links them into a relocatable archive, emits Cargo link directives, and validates undefined and defined symbols with `nm`.

## Dependencies

Dependencies are `cc`, Cargo environment variables, filesystem/process APIs, musl source layout, `sed`, `nm`, the platform C compiler, and local `c_patches` headers and aliases.

## Integration Points

The script is the link-time bridge between raw musl C code and safe Rust wrappers in `src/lib.rs`. It also protects consumers from accidentally linking system math symbols.

## Risks

Risks include target-specific musl source selection, arch assembly sources being skipped, `MULTIPLE_SYMBOLS` drift, tool availability (`sed`, `nm`), and the `sym[1..]` prefix check assuming nonempty symbol names. Incorrect prefixing can silently compare against host libc instead of the bundled library if validation misses it.

## Test/Build Signals

Signals include build-script success, absence of disallowed undefined or unprefixed symbols, and runtime wrapper tests in `src/lib.rs`. Cargo rerun directives watch `c_patches` and the musl source tree.
