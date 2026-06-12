# Research: sources/newlib-cygwin/config/stdint.m4

## Purpose

`stdint.m4` generates a portable replacement or wrapper header for C99 fixed-width integer types. It is used when a project needs a dependable local header even on systems with missing or incomplete `stdint.h`/`inttypes.h`.

## Important APIs and Data Structures

- `GCC_STDINT_TYPES` requires Autoconf's fixed-width integer type checks.
- `GCC_HEADER_STDINT([HEADER-TO-GENERATE], [HEADERS-TO-CHECK])` emits the generated header, defaulting to `_stdint.h`.
- Important detection variables include `acx_cv_header_stdint`, `acx_cv_header_stdint_kind`, `acx_cv_type_int8_t`, `acx_cv_type_int16_t`, `acx_cv_type_int32_t`, `acx_cv_type_int64_t`, and `acx_cv_type_intptr_t`.
- It tracks standard Autoconf type and size cache variables such as `ac_cv_type_uintptr_t`, `ac_cv_type_uint64_t`, and `ac_cv_sizeof_void_p`.

## Control Flow

The macro searches for a compliant `stdint.h`, then `inttypes.h`, `sys/inttypes.h`, and caller-provided headers. If no complete header exists, it looks for incomplete headers with `uint32_t`, then `u_intXX_t` style types, then falls back to manual size detection. It computes missing integer, pointer, least, fast, and max-width types, then registers an `AC_CONFIG_COMMANDS` action that writes `tmp-stdint.h` and replaces the target header only when content changed.

## Dependencies

It depends on a C compiler, Autoconf type/size checks, `<sys/types.h>`, optional system integer headers, and generated-config command support. It also relies on compiler-specific fallbacks for `long long`, GNU extensions, and Microsoft/Borland/Watcom `__int64`.

## Integration Points

Projects invoke `GCC_HEADER_STDINT` from configure.ac and include the generated header from installable project headers. The output prevents source code from needing many scattered `HAVE_STDINT_H` checks.

## Risks

Generated typedefs are based on compile-time size probes and guard macro conventions, so unusual ABIs can expose incorrect assumptions. The macro warns about generating a file literally named `stdint.h` or `inttypes.h` because that can shadow system headers. Missing 8-, 16-, or 32-bit basic types cause configure errors.

## Test and Build Signals

Configure should report which header kind is used and any manually detected type equivalents. The generated header should be stable across repeated configure runs, compile with system headers, and provide `int8_t`, `uint32_t`, `uintptr_t`, `int_least*`, `int_fast*`, and `uintmax_t` as needed.
