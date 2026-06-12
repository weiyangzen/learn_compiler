# Research: sources/llvm-project/polly/lib/External/isl/isl_list_private.h

## Purpose
`isl_list_private.h` declares private helpers for generated isl list types. Its current role is to expose a `peek` function declaration macro for internal code that needs borrowed element access.

## Important APIs/Data Structures
- `ISL_DECLARE_LIST_FN_PRIVATE(EL)` emits `isl_<EL>_list_peek(__isl_keep isl_<EL>_list *list, int index)`.
- Includes `<isl/list.h>` for public list type declarations and ownership annotations.

## Control Flow
- No runtime control flow; this header emits declarations through a macro.

## Dependencies
- Depends on public list declarations and the `isl_<EL>` naming convention.
- The actual `peek` implementation comes from `isl_list_templ.c`.

## Integration Points
- Internal isl code can include this header to access borrowed list elements without taking a reference.
- Keeps private list accessors separate from the exported/public API declarations.

## Risks
- The macro assumes generated list names exactly match `isl_<EL>_list`.
- Borrowed access is only safe while the list remains alive and unmodified.

## Test/Build Signals
- Compile-time checks catch mismatches between the declaration macro and generated list implementations.
- Tests using internal list traversal indirectly validate that `peek` returns the expected borrowed element.
