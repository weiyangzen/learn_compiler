# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/concepts.hpp

## Purpose
This small compatibility header defines a single macro, `BOOST_MATH_FLOATING_POINT_TYPE`, that can expand to the C++20 `std::floating_point` concept or fall back to `typename`.

## Important APIs/Data Structures
`BOOST_MATH_FLOATING_POINT_TYPE` is the only exported interface. In sufficiently new language modes with usable `<concepts>`, it becomes `std::floating_point`; otherwise it remains a template-parameter placeholder.

## Control Flow
The preprocessor checks `__cplusplus` or `_MSVC_LANG` for a post-C++20 mode. It then tests `__has_include(<concepts>)` and excludes older Apple Clang versions. The selected branch either includes `<concepts>` and defines the concept macro, or defines the macro as `typename`.

## Dependencies
The only optional dependency is the standard `<concepts>` header. No Boost headers are included.

## Integration Points
Boost.Math templates can write signatures that are constrained on modern compilers while still compiling in older modes using the same source-level spelling.

## Risks
The language-version test uses `> 202000L`, which is intentionally broad but may miss unusual compiler macro values. Apple Clang detection is approximate and may need maintenance as vendor versions change.

## Test/Build Signals
Build signals are compile-only: one C++17 build should see `typename`, a C++20 build with `<concepts>` should accept constrained floating-point templates, and an Apple Clang compatibility build should verify the fallback path.
