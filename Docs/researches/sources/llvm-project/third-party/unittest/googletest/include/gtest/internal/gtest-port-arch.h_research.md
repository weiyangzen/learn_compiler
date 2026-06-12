# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/internal/gtest-port-arch.h

## Purpose

This private portability header detects the target operating system and defines `GTEST_OS_*` platform macros. It is separated from `gtest-port.h` so customization hooks can include or influence platform decisions without pulling in the full port layer.

## Important APIs/Data Structures

The file defines platform macros such as:

- Windows family: `GTEST_OS_WINDOWS`, `GTEST_OS_WINDOWS_MINGW`, `GTEST_OS_WINDOWS_MOBILE`, `GTEST_OS_WINDOWS_DESKTOP`, `GTEST_OS_WINDOWS_PHONE`, `GTEST_OS_WINDOWS_RT`, and `GTEST_OS_WINDOWS_TV_TITLE`.
- Unix-like and desktop systems: `GTEST_OS_CYGWIN`, `GTEST_OS_MAC`, `GTEST_OS_IOS`, `GTEST_OS_LINUX`, `GTEST_OS_LINUX_ANDROID`, BSD variants, Solaris, AIX, HPUX, QNX, Haiku, GNU/Hurd, and GNU/kFreeBSD.
- Embedded or specialized targets: `GTEST_OS_ESP8266`, `GTEST_OS_ESP32`, `GTEST_OS_XTENSA`, `GTEST_OS_QURT`, `GTEST_OS_NXP_QN9090`, and `GTEST_OS_NRF52`.

There are no functions or classes.

## Control Flow

Preprocessor conditionals test compiler-defined platform macros in priority order. The first matching branch defines the corresponding Google Test platform macro or macros. Apple and Windows API-family branches include platform headers to determine subtargets.

## Dependencies

Conditional dependencies include `<winapifamily.h>` for Windows API family detection and `<TargetConditionals.h>` for Apple target detection. Otherwise the header is self-contained.

## Integration Points

`gtest-port.h` includes this file and then uses the resulting `GTEST_OS_*` macros to select regex support, file-system support, death tests, thread primitives, path separators, environment handling, and system wrappers. Other Google Test headers use these macros under `#ifdef` feature branches.

## Risks

Order matters: broad macros such as `_WIN32`, `__APPLE__`, and `__linux__` must not swallow more specific targets before their subtarget macros are set. Some platform families define multiple macros intentionally. New target support belongs here before feature selection in `gtest-port.h`; otherwise downstream feature detection may default incorrectly.

## Test/Build Signals

Validation is primarily compile-time across target triples. Preprocessor tests should confirm the expected `GTEST_OS_*` macros for Windows desktop/mobile/MinGW, Apple macOS/iOS, Android, Linux, BSDs, and embedded targets. Downstream build failures in `gtest-port.h` often indicate missing or incorrect platform detection here.
