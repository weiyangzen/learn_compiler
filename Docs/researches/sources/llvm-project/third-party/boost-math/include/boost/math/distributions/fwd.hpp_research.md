# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/fwd.hpp

## Purpose

This header centralizes forward declarations for Boost.Math distribution classes and provides a macro that defines typedef aliases for many distributions at a chosen value type and policy. It lets distribution headers and users refer to distribution types without pulling in every full implementation header.

## Important APIs/Data Structures

- Forward declarations cover distributions such as `arcsine_distribution`, `beta_distribution`, `extreme_value_distribution`, `fisher_f_distribution`, `gamma_distribution`, `geometric_distribution`, `holtsmark_distribution`, `hyperexponential_distribution`, `normal_distribution`, `students_t_distribution`, and others.
- `BOOST_MATH_DECLARE_DISTRIBUTIONS(Type, Policy)` expands to typedefs like `normal`, `gamma`, `fisher_f`, `geometric`, and `weibull` for the supplied template arguments.
- All declarations live in `boost::math`.

## Control Flow

There is no runtime control flow. The file is purely declarative. Including it makes class templates visible to other headers, and invoking the macro creates aliases in the invocation scope.

## Dependencies

This header has no substantial implementation dependencies beyond the include guard and namespace declarations. It intentionally avoids including individual distribution implementations.

## Integration Points

Most distribution implementation headers include this file so they can coordinate declarations and aliases. The alias macro is an integration convenience for code that wants a consistent family of distribution typedefs for a custom `Type` and `Policy`. It also establishes the names used by trait checks and generic helpers that need to mention distribution templates before definition.

## Risks

Forward declarations must exactly match the eventual template signatures in implementation headers; any mismatch would break template instantiation. The macro omits `hyperexponential_distribution` from its typedef list even though it is forward declared, so users should not assume the macro covers every declaration in the file. Macro-generated typedefs can collide with local names if invoked in a broad namespace.

## Test/Build Signals

Build validation is primarily compile-time: include this header alone, reference forward-declared distribution pointer/reference types, and invoke `BOOST_MATH_DECLARE_DISTRIBUTIONS` with custom type and policy arguments. No runtime tests are applicable. No build command was run for this report.
