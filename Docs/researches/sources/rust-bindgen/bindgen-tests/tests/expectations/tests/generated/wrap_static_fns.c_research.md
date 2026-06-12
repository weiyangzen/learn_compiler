# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/generated/wrap_static_fns.c

## Purpose
This generated C wrapper expectation validates bindgen expectation output for static inline functions. It records the C shim that bindgen emits so Rust can link callable wrappers for otherwise non-exported inline symbols. 

## Important APIs and Data Structures
- Functions: `foo__extern`, `bar__extern`, `takes_ptr__extern`, `takes_fn_ptr__extern`, `takes_fn__extern`, `takes_alias__extern`, `takes_qualified__extern`, `takes_enum__extern`, `nevermore__extern`, `takes_fn_with_no_args__extern`, `no_extra_argument__extern`, `many_va_list__extern`, `wrap_as_variadic_fn1__extern`, `wrap_as_variadic_fn2__extern`
- Includes: `tests/headers/wrap-static-fns.h`

## Control Flow
The file is straight-line wrapper code: each emitted wrapper function forwards its arguments to the corresponding static inline source function and returns the result. Wrapper entry points present here: `foo__extern`, `bar__extern`, `takes_ptr__extern`, `takes_fn_ptr__extern`, `takes_fn__extern`, `takes_alias__extern`, `takes_qualified__extern`, `takes_enum__extern`, `nevermore__extern`, `takes_fn_with_no_args__extern`, `no_extra_argument__extern`, `many_va_list__extern`, `wrap_as_variadic_fn1__extern`, `wrap_as_variadic_fn2__extern`

## Dependencies
C includes: `tests/headers/wrap-static-fns.h`

## Integration Points
The file integrates with the bindgen expectation-test harness as the golden output for its source fixture. The wrapper C file is consumed with generated Rust bindings when static inline functions need linkable shims.

## Risks
wrapper signatures must match the static inline source exactly or calls will be undefined.

## Test and Build Signals
Contains 32 lines of expected output; must compile as C wrapper code.
