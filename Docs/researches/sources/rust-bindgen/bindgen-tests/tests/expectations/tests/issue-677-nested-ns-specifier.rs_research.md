# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-677-nested-ns-specifier.rs

## Purpose
checks nested namespace specifier lowering into Rust modules.

## Important APIs/Data Structures
modules `root::foo::bar` and type alias `bar = c_int`.

## Control Flow
no runtime control flow; module resolution and alias visibility are compile-time only.

## Dependencies
depends on `std::os::raw::c_int` and generated `root` imports.

## Integration Points
integrates C++ nested-name specifiers with bindgen's nested Rust module structure.

## Risks
risk is wrong `super` depth or alias placement that makes `root::foo::bar::bar` unavailable.

## Test/Build Signals
successful compilation of the nested module path and alias is the build signal.
