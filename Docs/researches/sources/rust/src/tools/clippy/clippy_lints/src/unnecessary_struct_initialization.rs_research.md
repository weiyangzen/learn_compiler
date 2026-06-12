# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_struct_initialization.rs

## Purpose
This lint detects struct literals that rebuild an identical value from another instance, such as `S { ..a }` or `S { field: a.field }`, and suggests using the original value directly.

## Important APIs/Data Structures
The pass is `UnnecessaryStruct`. Helpers include `base_is_suitable`, `same_path_in_all_fields`, `check_references`, `path_matches_base`, and `ident_without_range_desugaring`.

## Control Flow
`check_expr` matches struct expressions, skips macro ranges, finds whether all explicit fields come from the same source path with matching field names, then combines that with tail/base information. It selects a replacement span from the source path or base expression and emits a machine-applicable replacement when reference/mutability constraints are suitable.

## Dependencies
It depends on HIR struct expressions, type checking, source snippets, `is_copy`, parent expression lookup, mutability analysis, path resolution, and range-desugaring span handling.

## Integration Points
This standalone `LateLintPass` works on expression nodes and does not require configuration.

## Risks
The lint documentation notes false positives when the base is a place expression that cannot be moved out of. The helper mitigates reference-context and non-Copy dereference cases but cannot fully model all move/place constraints.

## Test/Build Signals
Tests should cover pure base update, all-fields-from-same-source, mixed fields and base, mutable/reference contexts, Copy and non-Copy dereferences, empty structs skipped, range desugaring, and macro spans. Build risk is moderate around HIR struct tail representation.
