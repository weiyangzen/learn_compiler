# Research: sources/yasm/modules/preprocs/yapp/tests/params.asm

## Purpose
Tests YAPP parameterized `%define` argument parsing with nested parentheses and commas.

## Important APIs/Data Structures
Defines `%define foo(a, b) (a)+(b)` and invokes `foo((a+b,c),(d*e,f))`.

## Control Flow
The preprocessor must count only the top-level comma between arguments while preserving commas inside nested parentheses, then substitute `a` and `b`.

## Dependencies
Depends on `expand_macro` argument scanning, `parennest` tracking, parameter-table construction, and `expand_token_list`.

## Integration Points
Run by `yapp_test.sh` and compared to `params.pre`.

## Risks
Nested delimiters are handled manually and braces are noted as TODO, so complex macro arguments are fragile.

## Test/Build Signals
The expected `.pre` output confirms correct two-argument expansion for this nested-parentheses case.
