# Research: sources/newlib-cygwin/newlib/libc/stdio/vfiwscanf.c

## Purpose

`vfiwscanf.c` builds the integer-only wide-character scanner by defining `INTEGER_ONLY` and including `vfwscanf.c`. It emits wide scanning symbols without floating-point conversion support.

## Important APIs and Data Structures

- `INTEGER_ONLY` maps `VFWSCANF` to `vfiwscanf`, `_VFWSCANF_R` to `_vfiwscanf_r`, and `__SVFWSCANF_R` to `__svfiwscanf_r`.
- The included implementation uses `wint_t`, `wchar_t`, wide scansets, and conversion flags such as `LONG`, `SHORT`, `SUPPRESS`, and `MALLOC`.
- String-only builds use `_sungetwc_r`, `__ssrefill_r`, and `_sfgetwc_r` substitutions.

## Control Flow

This file's control flow is entirely inherited from `vfwscanf.c`. The scanner walks a wide format string, consumes matching input from a wide-oriented stream, applies width and length modifiers, stores converted values, and pushes back lookahead characters. Integer-only mode excludes the floating conversion path and its wide string-to-floating dependencies.

## Dependencies

The direct dependency is `vfwscanf.c`. Through it, this unit depends on reentrancy, wide-character classification, stdio internals, `errno.h`, `local.h`, and optional positional argument support.

## Integration Points

It supplies the wide integer-only scanner engine analogous to `vfiscanf.c` for narrow input. Wide `iscanf` wrappers and string scanners can link against the symbols generated here.

## Risks

Macro specialization must keep integer-only and full scanner symbols distinct. Wide scanning has additional risk around byte counts in `FILE` internals versus wide-character counts in user-visible behavior. String-only helper substitutions must preserve EOF and pushback semantics.

## Test and Build Signals

Build signals include integer-only wide scanner linkage without floating helpers. Runtime signals include correct wide `%d`, `%i`, `%u`, `%x`, `%s`, `%c`, scanset handling, width limits, assignment suppression, and EOF/match failure behavior.
