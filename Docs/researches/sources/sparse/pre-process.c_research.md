# Research: sources/sparse/pre-process.c

## Purpose
`pre-process.c` implements Sparse's token-list preprocessor: macro definition and expansion, conditional preprocessing, include search, command-line synthetic directives, built-in dynamic macros, and macro dumping.

## Important APIs/Data Structures
- Public APIs include `preprocess()`, `predefine()`, `predefine_nostd()`, `predefine_strong()`, `predefine_weak()`, and `dump_macro_definitions()`.
- Global include-path state uses `includepath[]` plus moving pointers for quote, angle, system, and dir-after searches.
- Macro expansion uses token types such as `TOKEN_ARG_COUNT`, `TOKEN_MACRO_ARGUMENT`, `TOKEN_QUOTED_ARGUMENT`, `TOKEN_STR_ARGUMENT`, `TOKEN_CONCAT`, `TOKEN_GNU_KLUDGE`, and `TOKEN_UNTAINT`.
- `struct arg` tracks raw, expanded, and stringified macro arguments plus usage counts.

## Control Flow
`preprocess()` enables preprocessing, initializes directive and dynamic-macro symbols, and calls `do_preprocess()`. The main loop scans tokens, dispatches lines beginning with `#`, tracks stream begin/end tokens, manages false conditional nesting, removes tokens from inactive branches, and expands identifiers through `expand_one_symbol()`. Macro definition parsing builds optional argument lists, rewrites body tokens for arguments/stringification/concatenation, and stores expansions in macro symbols. Include handling expands or parses include filenames, searches configured paths, tokenizes included files, and honors `#pragma once` and include-guard detection.

## Dependencies
Includes `lib.h`, `allocate.h`, `parse.h`, `token.h`, `symbol.h`, `expression.h`, and `scope.h`, plus C/POSIX headers. It calls tokenizer, expression constant evaluation, symbol lookup/binding, diagnostics, stream tracking, and option globals such as `base_filename`, `standard`, `Wpedantic`, and `preprocessing`.

## Integration Points
- Command-line options inject internal directives consumed here: `#add_include`, `#add_isystem`, `#add_dirafter`, `#split_include`, `#nostdinc`, and `#argv_include`.
- Predefined macro generation calls `predefine*()` to register compiler/target macros.
- Parser receives the token stream after preprocessing has removed directives and expanded macros.
- `__has_attribute` and related dynamic macros query parser keyword/builtin symbol tables.

## Risks
- Macro expansion mutates linked token lists in place, so pointer ownership and `TOKEN_UNTAINT` handling are delicate.
- Include-path pointer arithmetic is order-sensitive and bounded by `INCLUDEPATHS`.
- Conditional nesting uses global `false_nesting`; malformed streams can affect later tokens until stream-end recovery.
- Token concatenation accepts only combinations recognized by `combine()`, so new token kinds need deliberate handling.

## Test/Build Signals
- Tests should cover object/function macros, variadic macros, `#`, `##`, GNU `,##__VA_ARGS__`, recursive expansion blocking, `defined`, inactive branches, include path ordering, include guards, and macro dumps.
- Build failures may surface from token enum changes or missing dynamic identifiers.
