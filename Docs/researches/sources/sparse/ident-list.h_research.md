# Research: sources/sparse/ident-list.h

## Purpose
`ident-list.h` is an X-macro list of special identifiers, keywords, builtin names, and reserved symbols that sparse interns and uses throughout parsing/evaluation.

## Important APIs/Data Structures
- The interface is repeated macro invocations such as identifier-list entries, depending on how the includer defines the macro.
- Names include C keywords, GNU extensions, builtin functions, predefined identifiers, and internal symbolic identifiers used by parser/semantic code.

## Control Flow
There is no runtime control flow in the file. Including code expands the list to build identifier objects, declarations, switch tables, or recognizers.

## Dependencies
The list itself has no include guard or direct includes because it is intended for repeated X-macro expansion.

## Integration Points
`expression.c` relies on identifiers such as `__func__`, `__FUNCTION__`, `__PRETTY_FUNCTION__`, `__builtin_types_compatible_p`, `__builtin_offsetof`, and `_Generic`. Other parser and symbol code use entries for keywords, attributes, and builtin hooks.

## Risks
Changing an identifier name can break pointer-identity comparisons against generated `*_ident` objects. Adding/removing entries affects global keyword and builtin recognition.

## Test/Build Signals
Build all files that include the X-macro list. Parser tests should cover representative identifiers referenced by expression parsing and builtin setup.
