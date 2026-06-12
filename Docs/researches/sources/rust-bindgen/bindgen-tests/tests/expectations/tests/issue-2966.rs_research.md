# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-2966.rs

## Purpose
checks visibility translation for transparent wrapper newtypes.

## Important APIs/Data Structures
transparent structs `pub_var1`, `pubcrate_var2`, and `private_var3` with public, crate-visible, and private fields.

## Control Flow
no runtime flow; item visibility is the key output.

## Dependencies
depends on `std::os::raw::c_char` pointer types.

## Integration Points
integrates bindgen visibility analysis with Rust tuple-struct field visibility.

## Risks
risk is exposing private C++ members or hiding public API unintentionally.

## Test/Build Signals
build signal is successful compilation with distinct field visibilities in `repr(transparent)` structs.
