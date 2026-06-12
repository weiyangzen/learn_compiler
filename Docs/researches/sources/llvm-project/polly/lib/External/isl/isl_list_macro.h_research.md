# Research: sources/llvm-project/polly/lib/External/isl/isl_list_macro.h

## Purpose
`isl_list_macro.h` provides token-concatenation macros used by isl's generic list templates. It lets a template instantiate type names and function names for a selected element base.

## Important APIs/Data Structures
- `CAT`, `xCAT`, `FN`, and `xFN` concatenate macro-expanded tokens.
- `EL` expands to `isl_<EL_BASE>`.
- `LIST(EL)` expands an element type to its list type, for example `isl_aff_list`.

## Control Flow
- This file has no runtime control flow. It is included by templates before they emit declarations or definitions.
- It undefines and redefines `EL` so each includer can set `EL_BASE` and get the correct concrete element name.

## Dependencies
- Depends entirely on the including context defining `EL_BASE`.
- Used by list implementation, list reading, and printer templates.

## Integration Points
- Enables `isl_list_templ.c`, `isl_list_templ.h`, `isl_list_read_templ.c`, and `isl_list_read_yaml_templ.c` to generate repeated list APIs without duplicating source text.
- The resulting symbols match the naming convention used by public isl list APIs.

## Risks
- Macro pollution is intentional but fragile; includers must define/undefine the right names in the right order.
- Token-paste errors can generate invalid symbols that are only visible after preprocessing.

## Test/Build Signals
- Compile-time instantiation for every list element type is the main signal.
- Preprocessor or generated-source inspection can confirm symbol names when adding a new list kind.
