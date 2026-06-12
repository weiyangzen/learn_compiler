# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/qualify_method_call.rs

## Purpose
Implements `qualify_method_call`, which rewrites method-call syntax such as `value.method(arg)` into a fully qualified function call such as `Type::method(&value, arg)` or `Trait::method(&value, arg)`.

## Important APIs/data structures
- `qualify_method_call(acc, ctx)` is the assist entry point.
- `item_for_path_search(db, item)` chooses whether path search should target the self type, containing trait, or original item.
- `item_as_assoc(db, item)` converts a resolved namespace item to a HIR assoc item when possible.
- `QualifyCandidate::ImplMethod` from `qualify_path.rs` performs the actual method-call syntax rewrite.
- HIR types include `AssocItem`, `AssocItemContainer`, `ModuleDef`, `ItemInNs`, and `resolve_method_call`.

## Control flow
1. Finds the method name reference at the cursor and the parent `MethodCallExpr`.
2. Resolves the method call to a HIR function.
3. Determines the current module, edition, import path config, and target item for path search.
4. Uses `current_module.find_path` to locate a usable path to the method receiver type or trait.
5. Registers a rewrite assist that delegates to `QualifyCandidate::ImplMethod::qualify`.
6. The delegated rewrite converts self access into the appropriate first argument form based on method receiver mode.

## Dependencies
- Depends on HIR method resolution and associated item container inspection.
- Depends on `qualify_path.rs` shared qualification machinery.
- Depends on import path configuration, current crate edition, and module path search.

## Integration points
- Registered as `AssistId::refactor_rewrite("qualify_method_call")`.
- Shares `QualifyCandidate` with unresolved-path qualification, reducing duplicate call-rewrite logic.
- Uses `builder.make_editor(call.syntax())` and `builder.add_file_edits` for local structured edits.

## Risks
- Path search must choose the correct item: inherent impl methods use the self ADT, trait impl methods use the trait.
- Method receiver access (`&self`, `&mut self`, owned self) must be converted accurately to avoid behavior changes.
- The assist relies on successful semantic resolution and is unavailable in unresolved or ambiguous cases.
- Generic arguments and existing call arguments are preserved by the shared qualifier, so regressions there affect this handler.

## Test/build signals
- Tests cover inherent methods, references, mutable references, owned receivers, generic args, trait methods, external paths, and not-applicable cases.
- Build signal is the ide-assists crate tests plus compile-time coupling to `QualifyCandidate`.
