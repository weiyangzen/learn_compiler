# Research: sources/llvm-project/polly/lib/External/isl/isl_check_named_params_templ.c

## Purpose

`isl_check_named_params_templ.c` is a small template that adds a type-specific check ensuring all parameters of an isl object are named.

## Important APIs/Data Structures

- Template macros `xFN` and `FN` generate a function named `TYPE_check_named_params`.
- `FN(TYPE,check_named_params)()` returns `isl_stat` after checking the object's space.
- The generated function relies on `FN(TYPE,peek_space)()` and `isl_space_check_named_params()`.

## Control Flow

The generated function simply peeks at the object's space and forwards it to `isl_space_check_named_params()`. Any error reporting and validation logic lives in the space helper.

## Dependencies

The includer must define `TYPE` and provide `TYPE_peek_space`. The template also depends on `isl_stat` and the space checking API being available in the including translation unit.

## Integration Points

This template is included by object implementations that expose public or internal APIs requiring named parameters before operations such as alignment, binding, or serialization.

## Risks

Because the template is tiny, the main risk is incorrect instantiation: a type without a stable `peek_space` method or with nonstandard ownership could generate an invalid function. The template does not handle null objects itself beyond whatever `peek_space` and `isl_space_check_named_params()` do.

## Test/Build Signals

Build signals include successful instantiation for each type that includes the template. Runtime signals include accepting spaces with all named parameters and producing an isl error status for unnamed parameters.
