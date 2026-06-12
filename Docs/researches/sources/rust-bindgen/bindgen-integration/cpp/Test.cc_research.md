# Research: sources/rust-bindgen/bindgen-integration/cpp/Test.cc

## Purpose
Provides the C++ definitions linked into bindgen integration tests, including class statics, constructors, destructors, bitfield assertion methods, prefixed symbols, and aggregate-return helpers.

## Important APIs/Data Structures
Defines `Test::COUNTDOWN`, `Test::COUNTDOWN_PTR`, `Test::countdown`, `Test::name`, overloaded `Test` constructors, virtual destructor counters, `AutoRestoreBool`, `bitfields::*::assert` methods, `my_prefixed_function_name`, and `coord`.

## Control Flow
The build script compiles this file into `libtest.a`; Rust tests call generated FFI bindings to exercise static arrays, overloaded constructors, destructors, bitfield setters/getters, renamed symbols, and homogeneous aggregate returns.

## Dependencies
Includes `Test.h` and relies on the declarations and layout defined there. It is compiled as C++ by `cc::Build` in `build.rs`.

## Integration Points
This is the native implementation side of `bindgen-integration/src/lib.rs` tests.

## Risks
C++ ABI and bitfield layout can vary by compiler/target; destructor counter tests rely on object lifetime and generated destructor bindings; aggregate-return behavior is platform ABI sensitive.

## Test/Build Signals
Integration tests such as static array, static method, constructor overload, bitfield, destructor, rename, and aggregate tests fail if this file drifts from generated bindings.
