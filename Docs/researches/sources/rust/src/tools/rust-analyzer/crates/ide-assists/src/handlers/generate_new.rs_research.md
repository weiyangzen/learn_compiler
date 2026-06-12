# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_new.rs

## Purpose
This handler implements the `generate_new` assist for rust-analyzer. It adds a `fn new(...) -> Self` constructor for a struct, either by inserting the method into an existing inherent `impl` or by generating a new `impl` block after the struct. It supports record and tuple structs and intentionally rejects unit structs.

## Important APIs/Data Structures
- `generate_new(acc, ctx)` is the exported assist entry point.
- `ast::Struct`, `StructKind::Record`, and `StructKind::Tuple` drive applicability and field collection.
- `NameGenerator` suggests tuple-field parameter names from resolved field types, falling back to `_0`, `_1`, and similar generated names.
- `find_struct_impl` finds an existing inherent impl that does not already provide `new`.
- `generate_impl_with_item` builds a new generic-aware impl block when no reusable impl exists.
- `use_trivial_constructor_with_factory` detects fields that can be initialized without taking a constructor parameter, such as unit structs, unit enum variants, and other trivial constructors.
- `SyntaxEditor`, `SyntaxFactory`, `Position`, and `AstNodeEdit::indent` build and place the generated function.

## Control Flow
The assist first finds a struct at the cursor and converts its fields into `(name, type)` pairs. Record fields keep their declared names; tuple fields get synthesized names based on semantic type information. Unit structs return `None`.

The handler then searches for a suitable existing impl and resolves the current module so it can compute paths for trivial constructors. Inside the assist edit, it evaluates each field type for trivial construction. Fields with trivial constructors are omitted from the `new` parameter list and receive direct initializer expressions in `Self { ... }` or `Self(...)`. Other fields become parameters and are forwarded into the constructor expression.

The generated function uses the struct visibility, returns `Self`, and is indented one level inside an impl. If an existing impl has an associated item list, `new` is inserted just after the left brace; if the impl lacks braces, a new associated item list is added. If no impl is found, a fresh impl block is inserted after the struct. Snippet support adds a tab stop before `new` and, for tuple structs, links matching parameter and tuple-argument placeholders for non-trivial fields.

## Dependencies
The handler depends on syntax AST construction and editing, semantic type resolution, import/path search helpers, rust-analyzer assist registration, and crate utilities for impl discovery/generation. It uses HIR module and crate edition information to render constructor paths correctly.

## Integration Points
This assist integrates with the ide-assists registry through `AssistId::generate("generate_new")`. It relies on `AssistContext` for cursor lookup, semantic resolution, configuration, snippet capability, and file edit routing. It also shares constructor-detection behavior with other assists through `ide_db::use_trivial_constructor`.

## Risks
Applicability depends on successful semantic type resolution for tuple field naming and trivial constructor detection; unresolved types fall back to generated names or normal parameters. Trivial-constructor path generation can fail when an ADT path is unavailable. Existing-impl reuse is delegated to `find_struct_impl`, so duplicate `new` prevention depends on that utility. Formatting is manually assembled around insertion positions, making indentation regressions possible for unusual impl shapes.

## Test/Build Signals
The embedded tests cover zero-field record structs, generic and lifetime-generic structs, public fields, existing impl reuse, nested module indentation, tuple structs, visibility propagation, and trivial zero-sized/unit-variant field initialization. These tests are the primary local signal for correctness of generated text, applicability, snippet placement, and indentation.
