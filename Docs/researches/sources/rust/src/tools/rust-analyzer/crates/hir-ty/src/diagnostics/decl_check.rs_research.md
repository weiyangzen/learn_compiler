# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/diagnostics/decl_check.rs

## Purpose
`decl_check.rs` validates declaration and binding names against Rust style conventions. It reports incorrect case for modules, traits, functions, function-body bindings, structs, unions, enums, enum variants, fields, constants, statics, and type aliases.

## Important APIs/Data Structures
- `incorrect_case(db, owner)` is the public entrypoint and returns `Vec<IncorrectCase>`.
- `CaseType` describes expected casing: lower snake, upper snake, or upper camel.
- `IdentType` categorizes the declaration being diagnosed for user-facing messages.
- `IncorrectCase` stores the file, AST pointer to the name, expected case, identifier kind, current text, and suggested replacement text.
- `DeclValidator` owns the database reference and diagnostic sink.
- `Replacement` carries the current `Name`, suggested text, and expected case while source AST nodes are located.

## Control Flow
`incorrect_case` constructs a `DeclValidator`, dispatches `validate_item`, and returns the sink. `validate_item` switches on `ModuleDefId` and routes to specific validators for modules, traits, functions, ADTs, constants, statics, and aliases.

ADTs dispatch to struct, enum, or union validators. Each validator first checks the item name where appropriate, then checks child fields or variants. Function validation skips extern blocks, skips associated functions in trait impls, honors the `no_mangle` plus non-Rust-ABI exemption, and scans function-body binding patterns. Binding validation uses the body source map to distinguish parameters from local variables and skips shorthand record-pattern fields.

The helper `create_incorrect_case_diagnostic_for_item_name` computes a replacement and resolves the item source. `create_incorrect_case_diagnostic_for_ast_node` extracts the concrete `ast::Name` and pushes an `IncorrectCase`.

## Dependencies
- `case_conv` provides the actual conversion and already-correct detection helpers.
- `hir_def` supplies definition IDs, item signatures, field data, body data, source lookup, attributes, ABI data, and containers.
- `hir_expand` supplies file IDs and `Name` handling.
- `syntax` supplies AST nodes, AST pointers, names, and raw-identifier checks.
- `HirDatabase` supplies type-layer access, including `impl_trait` for trait-impl-associated-item exemptions.

## Integration Points
- Exported through `diagnostics.rs` as `incorrect_case`, `CaseType`, and `IncorrectCase`.
- Consumes `Body::of` and `Body::with_source_map` to report function parameter and local binding names.
- Uses item signature queries such as `StructSignature::of`, `FunctionSignature::of`, and `TypeAliasSignature::of` to read declared names.
- Attribute checks integrate with Rust ABI and FFI style exceptions for `repr(C)`, extern statics/functions, and `no_mangle`.

## Risks
- Field and variant source matching assumes replacement candidates appear in source order and can be matched by name.
- Raw-identifier handling is applied to function-body bindings, but item-name paths rely on displayed names and source AST extraction.
- The rustc-style exemptions must remain aligned with expected diagnostics; changing `repr(C)`, extern, or trait-impl behavior can create false positives.
- Pattern validation skips shorthand record fields intentionally; changing that would report uses rather than declarations.
- Source-map failures silently skip diagnostics to avoid invalid AST pointers.

## Test/Build Signals
- Build success checks that all generic `Lookup` and `HasSource` bounds still match item ID and AST node pairs.
- Coverage markers in this file indicate intended branches for ignored extern, no-mangle, and trait-impl-associated items.
- Good behavioral tests should cover each `IdentType`, raw identifiers across editions, `repr(C)` ADTs, extern items, shorthand patterns, and source-map-backed function parameters.
