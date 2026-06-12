# Research: sources/llvm-project/polly/lib/External/isl/isl_test_cpp17.cc

## Purpose
This executable tests C++17-specific features of the default unchecked isl C++ bindings. It covers both optional-style `id::try_user` behavior and exception-based `id::user<T>()`.

## Important APIs/Data Structures
It includes `isl/cpp.h` and `isl_test_cpp17-generic.cc`. Local helpers include `die_impl`, `check_invalid`, and `test_user`. `test_user` attaches an `int` and a `std::string` to `isl::id` objects and validates typed retrieval through `user<T>()`.

## Control Flow
`main` allocates a context, sets abort-on-error, runs `test_try_user` from the generic include, then runs `test_user`. `check_invalid` executes lambdas expected to throw `isl::exception_invalid` for wrong requested types or missing user objects.

## Dependencies
The file depends on C++17 support, the default C++ binding exception hierarchy, standard exceptions, and string streams. It also depends on generated support for storing non-isl C++ objects inside `isl::id`.

## Integration Points
This file complements `isl_test_cpp17-checked.cc` by testing unchecked-only exception behavior. It helps ensure the generated C++17 id APIs are consistent across primitive and class user payloads.

## Risks
Only a small set of payload types is covered. If user-data type erasure changes, this test may catch obvious wrong-type behavior but not subtle ABI or ownership issues across shared libraries.

## Test/Build Signals
Success means `try_user` works, `user<int>` and `user<std::string>` return expected values, and wrong or missing types throw `isl::exception_invalid`.
