# Research: sources/rust-clippy/clippy_lints/src/transmute/mod.rs

## Purpose
Defines the transmute lint module, declares all transmute-related lint IDs, and implements the `Transmute` late lint pass that dispatches individual helper checks for unsafe or unnecessary `mem::transmute` calls.

## Important APIs/Data Structures
The module declares helper submodules and lints including `CROSSPOINTER_TRANSMUTE`, `EAGER_TRANSMUTE`, `MISSING_TRANSMUTE_ANNOTATIONS`, `TRANSMUTE_BYTES_TO_STR`, `TRANSMUTE_INT_TO_BOOL`, `TRANSMUTE_INT_TO_NON_ZERO`, `TRANSMUTE_NULL_TO_FN`, `TRANSMUTE_PTR_TO_PTR`, `TRANSMUTE_PTR_TO_REF`, `TRANSMUTE_UNDEFINED_REPR`, `TRANSMUTING_NULL`, `UNSOUND_COLLECTION_TRANSMUTE`, `USELESS_TRANSMUTE`, and `WRONG_TRANSMUTE`. `Transmute` stores `Msrv`, and `extract_struct_field` treats accessible single-field structs as their contained field for pointer-like suggestions.

## Control Flow
`check_expr` matches calls resolving to the `transmute` diagnostic item. It determines const context, source type including final expression adjustments, destination type, and source-adjustment state. `useless_transmute` runs first and short-circuits. The pass then extracts a single struct field when applicable and OR-dispatches the helper lints in priority order. If no helper lint fires, it runs `transmutes_expressible_as_ptr_casts`.

## Dependencies
The module depends on Clippy config/MSRV, rustc type checking and adjustment data, diagnostic item resolution, const-context detection, `Sugg`, and all transmute helper modules.

## Integration Points
This is the central registration point for transmute-related Clippy lints. The helper return booleans control whether later generic pointer-cast suggestions are attempted, preventing duplicate or conflicting diagnostics.

## Risks
Ordering is significant: more severe or precise lints must run before broad simplification lints. Type adjustments and single-field struct extraction can change which helper sees which type, so dispatch changes can affect diagnostics across many transmute cases.

## Test/Build Signals
No inline tests are present. Build coverage requires all helper modules and lint declarations to compile together. UI tests should exercise priority/overlap between useless, wrong, null, pointer/reference, int, collection, annotation, eager, and cast-expressible transmute cases.
