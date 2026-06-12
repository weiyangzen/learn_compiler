# Research: sources/rust-bindgen/bindgen/callbacks.rs

## Purpose
`callbacks.rs` exposes bindgen's public parse-callback API for consumers that need to customize macro handling, generated names, enum behavior, attributes, comments, field visibility, discovered-item reporting, and related generation decisions.

## Important APIs/Data Structures
- `ParseCallbacks` is the central trait with default no-op or default-behavior methods.
- `MacroParsingBehavior` controls whether individual macros are ignored or parsed normally.
- Re-exported types expose derive, enum, integer, and token classifications from internal modules and `cexpr`.
- `DiscoveredItemId` and `DiscoveredItem` identify structs, unions, aliases, enums, functions, methods, constants, and variables found during parsing.
- `DeriveInfo`, `AttributeInfo`, `FieldAttributeInfo`, `FieldInfo`, `ItemInfo`, `ItemKind`, `TypeKind`, and `SourceLocation` provide typed callback payloads.

## Control Flow
Bindgen calls trait methods at specific parse or codegen events. Macro callbacks run when macros are found or classified; naming callbacks can override generated item names and link names; enum callbacks can force variant behavior or rename variants; attribute callbacks add Rust attributes to generated types or fields; comment and field callbacks can transform comments or field metadata; discovery callbacks report items as they are found. Default implementations preserve standard bindgen behavior.

## Dependencies
- Depends on internal IR types for derive traits, enum values, integer kinds, and generated trait-support decisions.
- Depends on `cexpr` tokens for macro token inspection and mutation.
- Uses `std::fmt::Debug` as a supertrait requirement so callback implementations are printable/debuggable.
- The `cli_args()` hook is compiled only under the internal `__cli` feature.

## Integration Points
- `Builder::parse_callbacks` accepts implementations of this trait and lets users affect parsing/codegen without modifying bindgen internals.
- The test harness uses named callback fixtures via `tests/parse_callbacks`.
- `blocklisted_type_implements_trait()` integrates blocklisted external types with derive analysis for containing generated types.
- `new_item_found()` provides item-discovery integration for tooling that maps C/C++ declarations to generated Rust names.

## Risks
- Callback implementations can make generated output depend on external state or side effects.
- Incorrect trait answers for blocklisted types can cause invalid derives on generated Rust types.
- Name/link-name overrides can collide or produce invalid symbols if callbacks do not preserve Rust and linker constraints.
- Non-exhaustive info structs indicate future fields may be added, so external construction should be avoided.

## Test/Build Signals
- Unit and integration coverage comes through parse-callback test fixtures and any headers using `bindgen-parse-callbacks`.
- Build signals include optional `__cli` compilation for callback CLI argument roundtripping.
- API compatibility is visible to downstream crates because this is public customization surface.
