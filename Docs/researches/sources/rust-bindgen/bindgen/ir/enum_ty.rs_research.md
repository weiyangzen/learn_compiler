# Research: sources/rust-bindgen/bindgen/ir/enum_ty.rs

## Purpose
`enum_ty.rs` models C/C++ enumerations and enum variants in the IR. It parses Clang enum types, records representation type, variant values, comments, and per-variant custom behavior, then decides which Rust enum generation style should be used.

## Important APIs/data structures
- `EnumVariantCustomBehavior` supports `ModuleConstify`, `Constify`, and `Hide` decisions from callbacks or annotations.
- `Enum` stores `repr: Option<TypeId>` and `variants: Vec<EnumVariant>`.
- `Enum::from_ty` parses a `clang::Type` when it is `CXType_Enum`.
- `Enum::computed_enum_variation` chooses `EnumVariation` from options and regex sets.
- `EnumVariant` stores generated name, original allowlist name, optional comment, value, and custom behavior.
- `EnumVariantValue` represents boolean, signed, or unsigned constants.

## Control flow
- `from_ty` verifies the Clang type kind, obtains the enum declaration, resolves the underlying enum integer type, determines signedness or boolean status, and visits enum constant children from the definition cursor.
- For each constant it reads the correct value flavor, extracts annotations, asks parse callbacks for variant behavior/name overrides, applies annotation fallbacks, and pushes an `EnumVariant`.
- `computed_enum_variation` checks option regexes in precedence order: constified modules, bitfield newtypes, newtypes, global newtypes, rustified enums, non-exhaustive rustified enums, constified enums, then the default style.
- Anonymous enum matching can fall back to variant names when the enum type itself has no name.

## Dependencies
This file depends on `EnumVariation`, `BindgenContext`, `TypeId`, `Item`, `Type`, `TypeKind`, Clang wrappers/sys constants, `Annotations`, `ParseError`, and `RegexSet`.

## Integration points
- `Type::from_clang_ty` uses `Enum::from_ty` when constructing `TypeKind::Enum`.
- Codegen queries `computed_enum_variation`, `repr`, `variants`, variant comments, `force_constification`, and `hidden`.
- Allowlisting has special handling for anonymous top-level enums via variant names in `context.rs`.
- Parse callbacks customize both variant names and generation behavior.

## Risks
- The code assumes enum representation resolves to an integer-like type and panics otherwise.
- Forward declarations can have `repr: None`, so consumers must handle missing representation.
- Option precedence is observable behavior; reordering regex checks changes generated APIs.
- Anonymous enum matching by variant names can broaden matches unexpectedly when regexes are loose.

## Test/build signals
- There are no local tests.
- Generated bindings for enum styles, anonymous enums, annotation-driven hiding/constification, and signed/unsigned values are the key regression signals.
- Build failures may occur if codegen assumes `repr` always exists for forward-declared enums.
