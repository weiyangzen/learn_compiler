# Research: sources/rust/compiler/rustc_target/src/spec/crt_objects.rs

## Purpose
Defines CRT object tables that rustc injects before or after user objects for self-contained or target-specific linking, especially musl, MinGW, i686 MinGW, and WASI.

## Important APIs/Data Structures
The central type is `CrtObjects = BTreeMap<LinkOutputKind, Vec<Cow<'static, str>>>`. Helper constructors include `new`, `all`, `pre_musl_self_contained`, `post_musl_self_contained`, `pre_mingw_self_contained`, `pre_i686_mingw_self_contained`, `post_i686_mingw_self_contained`, `pre_i686_mingw`, `post_i686_mingw`, `pre_wasi_self_contained`, and `post_wasi_self_contained`.

## Control Flow
Each helper returns a map from `LinkOutputKind` to ordered CRT object filenames. The sequence encodes pre-link and post-link object order for executables, dylibs, PIC/non-PIC, static/dynamic, and WASI reactor mode.

## Dependencies
Depends on `LinkOutputKind` from `crate::spec`, plus standard `Cow` and `BTreeMap`.

## Integration Points
Base target option modules import these helpers to populate `pre_link_objects_self_contained`, `post_link_objects_self_contained`, and related fallback tables.

## Risks
CRT object order is linker-visible and can break startup, termination, unwinding, or C++ static library support. The file documents that rustc historically links only libc CRT objects, not gcc begin/end objects in every mode.

## Test/Build Signals
Signals include self-contained musl/MinGW/WASI link tests, static/dynamic executable smoke tests, cdylib builds, and startup/termination behavior checks.
