# Research: sources/rust/compiler/rustc_target/src/lib.rs

## Purpose
Defines the crate root for `rustc_target`, exposes its main modules, provides sysroot rustlib path helpers, and defines the `target_spec_enum!` macro used for target-spec enums.

## Important APIs/Data Structures
Exports modules `asm`, `callconv`, `json`, `spec`, and `target_features`. Important APIs are `relative_target_rustlib_path`, private `find_relative_libdir`, constant `RUST_LIB_DIR`, and macro `target_spec_enum!`.

## Control Flow
`relative_target_rustlib_path` asks `find_relative_libdir` whether to use configured libdir, `lib64`/`lib32`, or `lib`, then appends `rustlib/<target>`. The macro expands enum definitions with `FromStr`, `desc`, `ToJson`, serde string deserialization, `Display`, and optionally an open-ended `Other` variant.

## Dependencies
Uses standard path types and relies on `crate::json` plus `crate::spec::StaticCow` in macro expansions. Compile-time configuration comes from `CFG_LIBDIR_RELATIVE`.

## Integration Points
The libdir helpers are used by rustc sysroot/library lookup. The macro is foundational for target spec enums parsed from CLI/JSON.

## Risks
Libdir probing is host-sensitive and can affect installed toolchain discovery. Enum macro parse strings are serialized API; renames or alias changes can break target JSON compatibility.

## Test/Build Signals
Signals include crate compile tests, target JSON parsing/schema checks, and sysroot path tests on 32-bit/64-bit hosts or non-default `CFG_LIBDIR_RELATIVE`.
