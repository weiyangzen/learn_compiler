# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/internal/gmock-port.h

## Purpose
This header is GoogleMock's low-level portability layer. It delegates most platform support to GoogleTest's port header and defines GoogleMock-specific flag declaration/access macros.

## Important APIs/Data Structures
Public flag helpers include `GMOCK_FLAG_NAME_(name)` and `GMOCK_FLAG(name)`. Depending on whether `GTEST_HAS_ABSL` is defined, the header maps `GMOCK_DEFINE_*`, `GMOCK_DECLARE_*`, `GMOCK_FLAG_GET`, and `GMOCK_FLAG_SET` either to Abseil flags or to exported globals in namespace `testing`.

The file also enforces a minimum MSVC version of Visual C++ 2015.

## Control Flow
There is no runtime flow. Compile-time conditionals select the flag backend. With Abseil, flags are declared and defined through `ABSL_FLAG` and accessed through `absl::GetFlag`/`SetFlag`. Without Abseil, macros generate global variables and direct read/write access.

## Dependencies
It includes `<assert.h>`, `<stdlib.h>`, `<cstdint>`, `<iostream>`, `gmock/internal/custom/gmock-port.h`, and `gtest/internal/gtest-port.h`. When Abseil is enabled, it includes Abseil flag declaration and definition headers.

## Integration Points
`gmock/gmock.h` uses the declaration macros for public flags, and `src/gmock.cc` uses the definition/access macros for flag storage and parsing. Internal utilities and spec builders use `GMOCK_FLAG_GET` to read verbosity, leak detection, and default mock behavior.

## Risks
Flag macro changes can break ABI or source compatibility for users who programmatically inspect GoogleMock flags. The Abseil and non-Abseil branches must stay behaviorally aligned. Since custom port content is included first, local overrides can affect all downstream compilation.

## Test/Build Signals
Build coverage should include Abseil-flags and non-Abseil configurations, MSVC version checks, and translation units that declare, define, get, and set all three GoogleMock flags through the public macros.
