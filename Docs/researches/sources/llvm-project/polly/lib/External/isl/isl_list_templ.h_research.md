# Research: sources/llvm-project/polly/lib/External/isl/isl_list_templ.h

## Purpose
`isl_list_templ.h` declares the concrete list structure layout for a macro-selected element type and declares the generated `dup` helper. It is the structural companion to `isl_list_templ.c`.

## Important APIs/Data Structures
- `struct LIST(EL)` contains `ref`, `isl_ctx *ctx`, element count `n`, allocation size `size`, and pointer array `struct EL *p[1]`.
- Declares `FN(LIST(EL),dup)(__isl_keep LIST(EL) *list)`.
- Defines local `FN` and `LIST` token-paste helpers for includers that need the structure definition.

## Control Flow
- No runtime control flow exists in the header. It only defines data layout and a declaration.

## Dependencies
- Depends on the including context defining `EL` and providing `isl_ctx`.
- Must match the allocation and access assumptions in `isl_list_templ.c`.

## Integration Points
- Included where private code needs to know list internals rather than only the public opaque type.
- The structure layout supports reference-counted copy-on-write semantics in the implementation template.

## Risks
- The `p[1]` trailing storage idiom requires allocation sizes to account for `n - 1` extra slots exactly as in `isl_list_templ.c`.
- Any layout change affects every instantiated list type and ABI assumptions for private consumers.

## Test/Build Signals
- Build failures in list implementations catch mismatches between this layout and `isl_list_templ.c`.
- Memory checking around list allocation/growth is the useful runtime signal for layout mistakes.
