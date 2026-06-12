# Research: sources/rust-bindgen/bindgen-integration/build.rs

## Purpose
Generates integration-test bindings and support libraries at build time, covering parse callbacks, macro handling, depfile generation, static function wrapping, and external C wrapper compilation.

## Important APIs/Data Structures
Defines `MacroCallback` and `WrappedVaListCallback` implementing `bindgen::callbacks::ParseCallbacks`. Uses `Builder`, `EnumVariation`, `Formatter`, `cc::Build`, `CargoCallbacks`, `wrap_static_fns`, `depfile`, `clang_args`, and `write_to_file`.

## Control Flow
`main` calls `setup_macro_test` then `setup_wrap_static_fns_test`. The macro test compiles `cpp/Test.cc`, generates C++ bindings from `cpp/Test.h`, validates callbacks saw expected macros, writes `test.rs`, and checks the depfile. The static wrapper test generates bindings for `wrap-static-fns.h`, emits wrapper C, compiles it with `clang`, archives it with `ar`, and writes `extern.rs`.

## Dependencies
Depends on listed integration C++ files, `../bindgen-tests/tests/headers/wrap-static-fns.h` by relative path, libclang, clang, ar, Cargo `OUT_DIR`/`CARGO_MANIFEST_DIR`, and the `cc` crate.

## Integration Points
Feeds generated files consumed by `bindgen-integration/src/lib.rs` and links `libtest.a` plus `libwrap_static_fns.a` into test builds.

## Risks
Callback assertions fire at build time, so libclang macro behavior changes can break the build. Depfile paths are relative and platform-sensitive. The wrapper path has an aarch64-linux conditional workaround. Direct `clang` and `ar` invocations require those tools on PATH.

## Test/Build Signals
Successful `cargo test -p bindgen-integration` proves generated files compile, depfile output matches, macro callback counts match, and wrapper C compiles into a static archive.
