# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/user.hpp

## Purpose
This header is a user-editable configuration point for Boost.Math policy and performance defaults. In this vendored copy all options are commented out, documenting available macros rather than defining them.

## Important APIs/data structures
- Long-double math switch: `BOOST_MATH_NO_LONG_DOUBLE_MATH_FUNCTIONS`.
- Polynomial/rational tuning: `BOOST_MATH_POLY_METHOD`, `BOOST_MATH_RATIONAL_METHOD`, `BOOST_MATH_MAX_POLY_ORDER`, and `BOOST_MATH_INT_TABLE_TYPE`.
- Error policies: domain, pole, overflow, evaluation, underflow, and denorm policy macros.
- Precision and promotion policies: `BOOST_MATH_DIGITS10_POLICY`, `BOOST_MATH_PROMOTE_FLOAT_POLICY`, and `BOOST_MATH_PROMOTE_DOUBLE_POLICY`.
- Other policies include discrete quantile rounding, undefined assertions, max series/root iterations, and float128 enable/disable controls.

## Control flow
There is no runtime control flow. The file is only include guards, comments, and optional macro definitions left disabled by default.

## Dependencies
The header has no includes. It only uses preprocessor guards and comments.

## Integration points
Boost.Math configuration headers can include this file to let local users override default behavior before broader policy machinery is instantiated. It is a central customization surface for downstream builds.

## Risks
Editing this vendored header changes behavior globally and can make local builds diverge from upstream Boost.Math defaults. Because macros are compile-time controls, inconsistent inclusion order can produce surprising results if a macro is defined after dependent headers are already included. The documented root-iteration line lacks a leading `#` in the comment text, which is harmless as a comment but easy to copy incorrectly.

## Test/build signals
Build signals are configuration-oriented: compile with selected macros enabled, verify policy defaults in downstream functions, test float128 enable/disable combinations, and ensure no macros are accidentally defined in the default vendored state.
