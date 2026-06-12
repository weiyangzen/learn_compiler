# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/internal/gtest-type-util.h

## Purpose

This private header provides type-name and type-list utilities used by typed and type-parameterized Google Test suites. It also exposes the public `testing::Types` alias used by test authors to name type lists.

## Important APIs/Data Structures

- `CanonicalizeForStdLibVersioning` removes standard-library inline namespace details such as `std::__1` and normalizes comma spacing.
- `GetTypeName(const std::type_info&)` demangles or normalizes RTTI names when RTTI is enabled.
- `GetTypeName<T>()` returns a readable type name or `"<type>"` without RTTI.
- `internal::None` marks the end of recursive type and template lists.
- `GTEST_TEMPLATE_`, `TemplateSel`, `GTEST_BIND_`, and `Templates` encode template-template parameters into selectable types.
- `internal::Types` is a recursive type list with `Head` and `Tail`.
- `ProxyTypeList`, `is_proxy_type_list`, and `GenerateTypeList` prevent nested type-list construction.
- `testing::Types<Ts...>` is the public alias to `internal::ProxyTypeList<Ts...>`.

## Control Flow

Type-name flow starts with `typeid(T)` when RTTI is available, optionally demangles with `__cxa_demangle` or HP aCC support, strips MSVC `struct`/`class` prefixes, then canonicalizes standard-library spelling. Type-list flow is compile-time only: public `testing::Types` produces a proxy, and `GenerateTypeList` unwraps it into the recursive internal `Types` list while avoiding wrapping an existing proxy list again.

## Dependencies

The header includes `<string>`, `<type_traits>`, `<typeinfo>`, and `gtest/internal/gtest-port.h`. It conditionally includes `<cxxabi.h>` when `GTEST_HAS_CXXABI_H_` is true or `<acxx_demangle.h>` for HP aCC.

## Integration Points

`gtest-internal.h` uses these utilities for typed-test registration, type-parameterized test instantiation, and diagnostic type names. Public typed-test macros accept `testing::Types` and eventually consume the internal recursive list shape. Google Mock also relies on `GetTypeName<T>()`, according to the header comment.

## Risks

Demangling behavior and type-name spelling are compiler and standard-library dependent. Canonicalization intentionally removes inline namespace spelling and spaces, so tests that assert exact type names must match this policy. Without RTTI, all type names collapse to `"<type>"`, reducing diagnostics. Template-list utilities are compile-time contracts for macro expansions; changing their shapes can break typed-test registration.

## Test/Build Signals

Tests should exercise type-name output under GCC/libstdc++, libc++, MSVC, RTTI disabled, and demangling unavailable paths. Typed and type-parameterized test suites using `testing::Types`, single raw types, and template lists validate the compile-time list utilities.
