# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/destructure_struct_binding.rs

## Purpose
Implements `destructure_struct_binding`, which replaces a local struct binding or `self` parameter with a destructuring pattern and updates field usages in the current file.

## Important APIs/Data Structures
`Target` abstracts over `ast::IdentPat` and `ast::SelfParam`. `StructEditData` stores the selected target, HIR struct kind, resolved module path, visible fields, local usages, names already in scope, privacy state, reference state, and edition. Main helpers include `collect_data`, `destructure_pat`, `generate_field_names`, `update_usages`, and `build_usage_edit`.

## Control Flow
The assist resolves the target binding type, strips references, and requires a struct ADT. It determines visible fields from the current module, rejects inaccessible non-record destructuring, and records whether private or non-exhaustive members require `..`. It gathers same-file local usages and names in scope to avoid generated-name collisions. The edit constructs either a tuple-struct pattern, record pattern, or unit path pattern, inserts a `let ... = self;` for self parameters when needed, and replaces field accesses with the new binding names. Non-field usages of the old binding are replaced with `todo!()`.

## Dependencies
The handler depends heavily on HIR semantics: type lookup, struct kind, field visibility, module paths, attributes, local definition usages, and edition-aware field names. It also uses `mod_path_to_ast_with_factory`, `SearchScope::single_file`, `FxHashMap`, `FxHashSet`, `determine_ref_and_parens`, `cover_edit_range`, and syntax editing utilities.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("destructure_struct_binding")`. It integrates with local usage search rather than project-wide search because destructuring a local binding only requires same-file local references. It also supports function receiver transformations by inserting a destructuring let statement at the start of the body.

## Risks
Replacing non-field uses with `todo!()` intentionally leaves user follow-up and can make code incomplete. Reference bindings require careful wrapping/dereferencing so existing borrowed field usages retain type behavior. Private and non-exhaustive fields constrain which struct kinds can be safely destructured. Name collision avoidance depends on names visible at the last usage or binding site.

## Test/Build Signals
Tests cover record, tuple, unit, foreign-crate structs, non-exhaustive records, private fields, tuple/private rejection, nested record patterns, self parameters, reference and mutable bindings, name collisions, shorthand record fields, and non-field usage fallback to `todo!()`.
