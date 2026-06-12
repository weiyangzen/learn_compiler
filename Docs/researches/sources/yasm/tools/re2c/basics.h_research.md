# Research: sources/yasm/tools/re2c/basics.h

## Purpose
`basics.h` provides small portability typedefs and a bundled `PACKAGE_VERSION` for the embedded re2c copy.

## Important APIs/Data Structures
- Defines `inline` as `__inline__` for `_MSC_VER`.
- Typedefs `byte`, `word`, and `dword`.
- Defines `PACKAGE_VERSION "1.0.0"`.

## Control Flow
There is no runtime control flow; this header is included by lower-level headers such as `substr.h` to provide common types and version text.

## Dependencies
It depends only on preprocessor/compiler behavior. Consumers rely on it being included before code references the typedefs or `PACKAGE_VERSION`.

## Integration Points
`main.c` prints `PACKAGE_VERSION` for `-v`/`-V`. `substr.h` includes this file for shared basic definitions.

## Risks
Hard-coding `PACKAGE_VERSION` in a helper header can diverge from generated banners in `parser.c` and scanner comments. The generic typedef names may collide if included with other legacy code.

## Test/Build Signals
Compilation with MSVC-like and GCC-like compilers is the meaningful signal. `re2c -v` should print the version string from this header.
