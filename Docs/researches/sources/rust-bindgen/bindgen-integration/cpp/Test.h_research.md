# Research: sources/rust-bindgen/bindgen-integration/cpp/Test.h

## Purpose
Declares the C++ surface used by bindgen integration tests, intentionally covering macros, invalid/edge macro forms, classes, namespaces, bitfields, destructors, aliases, templates, renamed prefixed items, newtype aliases, and aggregate returns.

## Important APIs/Data Structures
Key declarations include `TESTMACRO_*`, `Test`, `ITest`, `VirtualDestructor`, `InheritsFromVirtualDestructor`, `testing::TypeAlias`, `bitfields::First` through `Seventh`, `AutoRestoreBool`, `WithWChar`, prefixed constants/functions/types, `Coord`, `coord`, `MyOrderedEnum`, `TestDeriveOnAlias`, `MyInt`, `MyBool`, `MyFloat`, and `MyChar`.

## Control Flow
The build script passes this header to bindgen with C++11 clang args and include path `include`; parse callbacks inspect and modify macros, rename prefixed items, add derives/attributes, blocklist one function, constify one enum, and mark selected aliases as newtypes.

## Dependencies
Includes `stub.h` from the integration include directory and depends on libclang's C++ parser for macro, bitfield, template, and ABI interpretation.

## Integration Points
Produces `OUT_DIR/test.rs`, which `src/lib.rs` includes and tests against `Test.cc` implementations.

## Risks
This header intentionally contains edge cases such as functional macros, non-UTF-8 string bytes, colon-valued macros, packed bitfield expectations, opaque template types, and C++ destructor semantics; small edits can alter generated Rust snapshots or runtime ABI.

## Test/Build Signals
The integration build script's macro assertions, depfile check, and Rust tests for generated bindings are the direct validation signals.
