# Research: sources/llvm-project/polly/lib/External/isl/isl_test_cpp17-checked.cc

## Purpose
This file tests the C++17-specific part of the checked isl C++ interface. It focuses on `isl::id::try_user` support for retrieving typed user data.

## Important APIs/Data Structures
The file selects checked bindings with `namespace isl { using namespace checked; }` and includes `isl_test_cpp17-generic.cc`. The generic include defines class `S`, uses `std::shared_ptr<S>`, constructs `isl::id` objects with attached user data, and verifies optional-like results from `try_user`.

## Control Flow
`main` allocates an isl context, sets `ISL_ON_ERROR_ABORT`, calls `test_try_user`, and frees the context. The local `die_impl` prints errors to `std::cerr` and exits.

## Dependencies
It depends on C++17-capable checked bindings, exception headers, iostreams, and isl options. The included generic body depends on `std::make_shared`/`std::shared_ptr` and `isl::id` user-data support.

## Integration Points
This file is the checked-mode counterpart to the unchecked C++17 test. It ensures `try_user` works without exception-based `id::user` support and that user data lifetime is compatible with checked binding objects.

## Risks
Coverage is limited to `try_user`; it does not test unchecked-only `user<T>()` exception behavior. A mismatch between checked id ownership and shared pointer lifetime would appear as premature or missing destructor signaling.

## Test/Build Signals
Build requires C++17 binding support. Runtime success means typed retrieval, wrong-type failure, missing-user failure, and destructor-driven cleanup all behaved as expected.
