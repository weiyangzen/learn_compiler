# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_tuple_return_type_to_struct.rs

## Purpose
Implements `convert_tuple_return_type_to_struct`, which introduces a new tuple struct for a function's tuple return type, updates the function body to construct it, and rewrites tuple destructuring usages of the function result.

## Important APIs/Data Structures
The entry point works from an `ast::RetType` containing an `ast::TupleType`. Important helpers are `add_tuple_struct_def`, `replace_body_return_values`, `replace_usages`, `augment_references_with_imports`, `node_to_pats`, and `tail_cb_impl`. It uses `UsageSearchResult` and `FileReference` to update call sites, and `FxHashSet` to avoid duplicate imports per module.

## Control Flow
The assist rejects tuple return fields containing `impl Trait`. It resolves the function definition and target module, chooses a struct name like `FooResult`, inserts a tuple struct near the function or enclosing impl/trait context, and replaces the return type. It walks the function body and wraps tuple tail expressions and return values with the new constructor. For usages, it updates matching function definitions in trait/impl contexts and rewrites tuple patterns in let, if-let, and match contexts into tuple-struct patterns. If call sites are in other modules, it computes and inserts imports.

## Dependencies
This handler depends on HIR module resolution, `Definition::Function` usage search, import insertion utilities, `mod_path_to_ast_with_factory`, tail-expression helpers from `ide_db::syntax_helpers::node_ext`, and syntax editing. It also uses `stdx::to_camel_case` for the generated struct name.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_tuple_return_type_to_struct")`. It can produce multi-file edits: definition insertion, function return/body edits, pattern rewrites at call sites, and `use` insertion for modules that need the new type in scope.

## Risks
Generated struct names can collide with existing items. Pattern rewriting only handles tuple patterns associated with calls detected through ancestor shape. Field accesses on returned tuple values are intentionally left unchanged in tests, so the new tuple struct preserves positional fields but not all destructuring expectations. Multi-module import insertion depends on accurate module paths and visibility decisions.

## Test/Build Signals
Tests cover simple functions, indentation, method returns, same-impl method usage, multiple usages, match and if-let tuple patterns, nested functions, trait/impl function updates, public visibility when used across modules, imports, tuple return tails, explicit returns, and rejection of unsupported tuple contents.
