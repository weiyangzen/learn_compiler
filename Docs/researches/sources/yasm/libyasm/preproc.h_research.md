# Research: sources/yasm/libyasm/preproc.h

## Purpose

`preproc.h` declares the preprocessor module interface used to feed parser modules with preprocessed source lines.

## Important APIs/Data Structures

`yasm_preproc_base` stores the active `yasm_preproc_module`. The module table includes metadata plus callbacks for create/destroy, line retrieval, included-file reporting, pre-include files, predefine/undefine macros, builtin definitions, and standard macro injection.

## Control Flow

The assembler creates a preprocessor with input filename, symbol table, linemap, and error set. Parsers call `get_line()` until input ends, while command-line setup can add include files and macro definitions through the dispatch macros.

## Dependencies

The interface references `yasm_symtab`, `yasm_linemap`, `yasm_errwarns`, and `yasm_preproc` types. Macro dispatch assumes concrete preprocessors begin with `yasm_preproc_base`.

## Integration Points

Parser modules list compatible preprocessors in `parser.h`, and preprocessing updates linemap state for diagnostics and listings. Object/parser standard macros are pushed through `add_standard()`.

## Risks

The returned line from `get_line()` is allocated and must be freed by callers according to module contract. Callback naming has a typo in comments (`errwarnning`), but the ABI is clear. Base-struct placement errors break all macro dispatch.

## Test and Build Signals

Signals include preprocessing includes and macros correctly, parser tests using raw and macro preprocessors, and line-map diagnostics matching original input after macro expansion and includes.
