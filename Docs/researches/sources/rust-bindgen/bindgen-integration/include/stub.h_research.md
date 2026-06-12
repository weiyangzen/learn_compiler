# Research: sources/rust-bindgen/bindgen-integration/include/stub.h

## Purpose
Acts as an intentionally empty include target used to verify that bindgen and depfile generation honor `-I include` paths.

## Important APIs/Data Structures
No APIs or data structures are declared; the file's path and existence are the data under test.

## Control Flow
`Test.h` includes `stub.h`; `build.rs` passes `-I include` to clang and later asserts the generated depfile mentions `include/stub.h`.

## Dependencies
Depends only on being present at the expected relative path inside the integration include directory.

## Integration Points
Connects the header include-resolution path to bindgen's depfile output validation.

## Risks
Removing or adding declarations changes the nature of the include test. Moving the file breaks `Test.h` and the depfile assertion.

## Test/Build Signals
`cargo test -p bindgen-integration` fails during build if clang cannot find this file or if depfile output omits it.
