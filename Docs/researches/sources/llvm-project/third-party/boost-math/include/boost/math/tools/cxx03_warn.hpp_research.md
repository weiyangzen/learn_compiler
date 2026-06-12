# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/cxx03_warn.hpp

## Purpose
This header enforces Boost.Math's removal of C++03 support. It detects missing C++11 feature macros and emits a hard preprocessor error when the compiler environment is too old.

## Important APIs/Data Structures
The exported symbols are internal preprocessor markers: `BOOST_MATH_SHOW_CXX03_WARNING` and `BOOST_MATH_CXX03_WARN_REASON`. The effective behavior is the final `#error`.

## Control Flow
After including `config.hpp`, the file checks a sequence of `BOOST_NO_CXX11_*` and related Boost.Config macros. The first detected missing feature sets the warning marker and reason. If any marker is set, preprocessing stops with an error stating that the minimum requirement is fully compliant C++11.

## Dependencies
It depends on `boost/math/tools/config.hpp`, which supplies Boost.Config-derived feature macros in non-standalone mode.

## Integration Points
Headers such as `detail/is_const_iterable.hpp` include this file to fail early when required language features are unavailable.

## Risks
The repeated `BOOST_NO_CXX11_NOEXCEPT` checks are redundant but harmless. The file name says "warn", while current behavior is a hard error; build tooling should not expect a soft diagnostic.

## Test/Build Signals
Build signals are compile-only: modern C++11+ configurations pass, while simulated missing feature macros trigger the expected error and reason macro before compilation proceeds.
