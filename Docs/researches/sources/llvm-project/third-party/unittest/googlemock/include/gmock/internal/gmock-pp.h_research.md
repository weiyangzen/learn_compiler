# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/internal/gmock-pp.h

## Purpose
This header provides the small preprocessor toolkit used by GoogleMock macro APIs, especially modern `MOCK_METHOD` and action/matcher macro machinery. It handles token concatenation, stringification, variadic argument counting, empty detection, conditional expansion, parenthesis detection/removal, and bounded repetition.

## Important APIs/Data Structures
Important public macros in this internal header include `GMOCK_PP_CAT`, `GMOCK_PP_STRINGIZE`, `GMOCK_PP_EMPTY`, `GMOCK_PP_COMMA`, `GMOCK_PP_IDENTITY`, `GMOCK_PP_NARG`, `GMOCK_PP_HAS_COMMA`, `GMOCK_PP_HEAD`, `GMOCK_PP_TAIL`, `GMOCK_PP_VARIADIC_CALL`, `GMOCK_PP_IS_EMPTY`, `GMOCK_PP_IF`, `GMOCK_PP_GENERIC_IF`, `GMOCK_PP_NARG0`, `GMOCK_PP_IS_BEGIN_PARENS`, `GMOCK_PP_IS_ENCLOSED_PARENS`, `GMOCK_PP_REMOVE_PARENS`, `GMOCK_PP_FOR_EACH`, `GMOCK_PP_REPEAT`, `GMOCK_PP_INC`, and `GMOCK_PP_COMMA_IF`.

## Control Flow
All behavior is preprocessor expansion. The implementation uses fixed arity tables up to 15 elements, recursive `FOR_EACH_IMPL_N` macros, token-paste dispatch, and the standard four-probe empty-argument detection technique. MSVC-specific expansion quirks are handled by wrapping macro calls in `GMOCK_PP_IDENTITY`.

## Dependencies
The header is self-contained and includes no other files. It is designed to be included by other macro-heavy GoogleMock headers.

## Integration Points
Macro definitions in `gmock-function-mocker.h`, `gmock-actions.h`, and `gmock-more-actions.h` depend on these utilities for parsing user-facing macro argument lists. `gmock-more-actions.h` uses `GMOCK_PP_IF` and `GMOCK_PP_IS_EMPTY` in `ACTION_TEMPLATE`.

## Risks
Preprocessor utilities are fragile and compiler-sensitive. The supported maximum of 15 tuple elements must be respected by users of `FOR_EACH` and `REPEAT`. Empty detection has a documented failure mode for macros that cannot be called with one argument.

## Test/Build Signals
The strongest signals are compile-only macro tests across GCC, Clang, and MSVC, especially empty arguments, parenthesized arguments, comma-containing types, and maximum arity. Failures will usually surface as confusing macro expansion errors in generated mock methods.
