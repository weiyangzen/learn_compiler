# Research: sources/rust/src/tools/miri/genmc-sys/cpp/include/ResultHandling.hpp

## Purpose
This header provides a small helper for converting GenMC verification errors into heap-allocated strings that can cross the CXX Rust/C++ boundary.

## Important APIs/Data Structures
The key function is `format_error(VerificationError err) -> std::unique_ptr<std::string>`. It uses `std::stringstream`, `std::format`, and GenMC's `VerificationError` formatting.

## Control Flow
`format_error` formats the incoming error into a stream, constructs a `std::string`, wraps it in `std::unique_ptr`, and returns it to callers.

## Dependencies
It depends on CXX's `rust/cxx.h`, GenMC `VerificationError.hpp`, and C++ standard formatting/string/memory headers.

## Integration Points
`MiriInterface.hpp` and `Exploration.cpp` use this helper whenever GenMC returns `VerificationError`, allowing Rust to receive an optional owned error message without exposing GenMC error enums through CXX.

## Risks
It assumes GenMC errors are formattable with `std::format("{}", err)` and stream insertion. C++ standard/library support for formatting custom types must match the compiler environment.

## Test/Build Signals
C++ compilation validates formatting support. Runtime GenMC error cases validate that messages are non-null and meaningful on the Rust side.
