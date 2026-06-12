# Research: sources/newlib-cygwin/config/tls.m4

## Purpose

`tls.m4` detects thread-local storage support at different levels: full target/runtime TLS, compiler/assembler TLS syntax support, and emulated TLS use. GCC runtime libraries use these results to choose native TLS or emutls paths.

## Important APIs and Data Structures

- `GCC_CHECK_TLS` checks end-to-end target TLS support and defines `HAVE_TLS`.
- `GCC_CHECK_CC_TLS` checks compiler/assembler support and defines `HAVE_CC_TLS`.
- `GCC_CHECK_EMUTLS` inspects generated assembly for `__emutls_get_address` and defines `USE_EMUTLS`.
- Cache variables include `gcc_cv_have_tls`, `gcc_cv_have_cc_tls`, and `gcc_cv_use_emutls`.
- The macros use the `--enable-tls` option through `GCC_ENABLE(tls, yes, [], [Use thread-local storage])`.

## Control Flow

The full TLS macro runs a `__thread` program when possible, retries with static linking if supported, then optionally verifies that separate pthreads get distinct addresses for the same TLS variable. In cross builds it falls back to link tests and, on GNU/Linux, shared-library TLS link checks. The compiler-only macro performs a compile test for `__thread`. The emutls macro emits assembly with `-S` and greps for `__emutls_get_address`.

## Dependencies

The file depends on canonical host names, `GCC_ENABLE`, the C compiler, linker, pthread headers/libraries, static/shared link support, and compiler assembly output conventions.

## Integration Points

Generated config headers expose `HAVE_TLS`, `HAVE_CC_TLS`, and `USE_EMUTLS` to GCC support libraries. Build systems use these defines to select native TLS models, compiler-only TLS code paths, or emulated TLS support.

## Risks

Run tests cannot execute during cross compilation, so the macro assumes libc TLS support if compile/link checks pass. Static TLS retries can fail on systems where static linking is unavailable, and pthread flag discovery is limited to no flag, `-pthread`, and `-lpthread`. Grepping assembly for emutls is compiler-output-specific.

## Test and Build Signals

Configure should report TLS capability checks and respect `--disable-tls`. Runtime tests should verify per-thread addresses differ when `HAVE_TLS` is defined, and builds using emutls should define `USE_EMUTLS` only when generated code actually calls the emutls helper.
