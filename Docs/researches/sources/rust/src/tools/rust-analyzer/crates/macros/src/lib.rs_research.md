# Research: sources/rust/src/tools/rust-analyzer/crates/macros/src/lib.rs

## Purpose
This proc-macro crate implements derives used by rust-analyzer internals: type visiting, type folding, generic type visiting, and RA fixture file-id upmapping.

## Important APIs and Data Structures
The exported derives are declared with `synstructure::decl_derive`: `TypeFoldable`, `TypeVisitable`, `GenericTypeVisitable`, and `UpmapFromRaFixture`. Implementation helpers include `type_visitable_derive`, `type_foldable_derive`, `generic_type_visitable_derive`, `upmap_from_ra_fixture`, and `has_ignore_attr`.

## Control Flow
Each derive rejects unions, configures bounds and binding style through `synstructure`, then emits trait implementations. `TypeVisitable` visits non-ignored fields and propagates `VisitorResult` breaks. `TypeFoldable` reconstructs variants while folding fields unless they have `#[type_foldable(identity)]` or `#[type_visitable(ignore)]`. `GenericTypeVisitable` visits all fields with a generic world exposer. `UpmapFromRaFixture` reconstructs values after calling `UpmapFromRaFixture::upmap_from_ra_fixture` on every field.

## Dependencies
The code depends on `quote` for code generation, `syn` for parsing attributes and generics, and `synstructure` for derive traversal. Generated code refers to `rustc_type_ir`, `hir_ty::next_solver`, and `ide_db::ra_fixture`.

## Integration Points
These derives reduce boilerplate in HIR/type-system structures and fixture support. Attribute contracts are part of the integration: `#[type_visitable(ignore)]` skips visits and also preserves fields during folding; `#[type_foldable(identity)]` preserves fields during folding only.

## Risks
Generated paths are absolute and assume dependent crates have the expected names in scope. Adding fields with ignored attributes can affect solver traversal correctness. The macros panic on unions, so applying them to unsupported data types is a compile-time error. Attribute parsing ignores malformed nested metadata errors by design.

## Test/Build Signals
There are no local unit tests. Expansion correctness is validated by compiling dependent crates and by tests in type-system and fixture code that rely on the generated implementations.
