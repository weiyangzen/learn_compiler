# Research: sources/valgrind/coregrind/m_compiler.c

## Purpose
This file supplies compiler/runtime helper symbols that may be missing from a given compiler configuration or required by specific compiler-generated code. It also provides UBSan handler stubs that make sanitizer-detected undefined behavior fail through Valgrind assertions.

## Important APIs and Data Structures
- Conditional builtin replacements include `__builtin_popcount`, `__builtin_popcountll`, `__builtin_clz`, `__builtin_clzll`, `__builtin_ctz`, and `__builtin_ctzll`.
- Intel compiler compatibility wrappers include variants of `__intel_*memcpy`, `_intel_fast_memcpy`, `__intel_*memset`, and `_intel_fast_memset`.
- UBSan handlers include type mismatch, arithmetic overflow, pointer overflow, bounds, shift, VLA bound, nonnull, and invalid builtin handlers.
- No persistent data structures are defined.

## Control Flow
- Builtin fallbacks compile only when the corresponding `HAVE_BUILTIN_*` config macro is absent.
- Popcount and ctz fallbacks use simple fixed-width loops; clz fallbacks use staged shifts.
- Intel wrappers forward directly to `VG_(memcpy)` or `VG_(memset)`.
- Each UBSan handler logs the handler name with `VG_(debugLog)` and then asserts false.

## Dependencies
- Includes `config.h` for feature macros.
- Uses core basics, libc base functions, assertions, and debug logging.
- Intel wrappers depend on `__INTEL_COMPILER`.

## Integration Points
- The build links these symbols into the core when the compiler expects them.
- UBSan-instrumented builds can link without libubsan and still trap undefined behavior through Valgrind's assertion path.
- Low-level memory helper wrappers keep compiler-generated calls inside Valgrind's libc abstraction.

## Risks
- Fallback builtins match GCC's undefined-zero contract for clz/ctz only by not explicitly guarding zero; callers must respect that contract.
- Implementations are simple rather than optimized, so they are suitable for compatibility rather than hot-path performance.
- UBSan handlers discard detailed sanitizer metadata because their signatures are `void`; they identify only the handler kind.
- The macro `HAVE_BUILTIN_POPCOUT` appears to be the configured spelling used here; changing config spelling without updating this file would alter fallback inclusion.

## Test and Build Signals
- Configure/build permutations with missing compiler builtins should link and run.
- ICC builds should resolve required Intel memory helper symbols.
- UBSan-enabled builds should link without external sanitizer runtime and assert when a handler is invoked.
- Small direct tests can compare fallback popcount/clz/ctz results against compiler builtins for nonzero valid inputs.
