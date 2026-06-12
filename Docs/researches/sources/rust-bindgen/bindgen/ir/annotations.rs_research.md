# Research: sources/rust-bindgen/bindgen/ir/annotations.rs

## Purpose

This file parses bindgen-specific annotations embedded in C/C++ documentation comments. These annotations let users influence IR and codegen behavior, such as hiding or opaquing items, replacing types, disabling derives, changing field visibility/accessors, constifying enum variants, and adding explicit derives or attributes.

## Important APIs/Data Structures

- `FieldVisibilityKind` models `private`, `crate`, and `public` field visibility and implements `FromStr`, `Display`, and `Default`.
- `FieldAccessorKind` models no accessor, regular accessor, unsafe accessor, and immutable accessor.
- `Annotations` stores all parsed annotation flags and lists, including `opaque`, `hide`, `use_instead_of`, derive/attribute lists, visibility, accessor kind, and enum-variant constification.
- `Annotations::new` constructs annotations from a clang cursor's parsed comment tree.

## Control Flow

`Annotations::new` initializes defaults, calls recursive `parse`, and returns `Some` only if a rustbindgen marker was found. `parse` looks for HTML start tags named `div` whose first attribute is `rustbindgen`; all tag attributes are then matched by name and mapped into fields. It recurses into child comments so annotations can be nested inside supported Doxygen comment structures. `parse_accessor` maps string values to accessor modes, defaulting unknown non-special values to regular accessors.

## Dependencies

The file depends on `crate::clang` for cursor/comment wrappers and `clang_sys::CXComment_HTMLStartTag` for comment kind identification. It uses standard `FromStr` and formatting traits.

## Integration Points

`comp.rs` attaches `Annotations` to fields as they are parsed. Other IR and codegen components query annotation accessors such as `opaque`, `hide`, `use_instead_of`, `disallow_copy`, `disallow_debug`, `disallow_default`, `must_use_type`, `visibility_kind`, `accessor_kind`, `derives`, `attributes`, and `constify_enum_variant`.

## Risks

- The parser requires the first tag attribute to be `rustbindgen`; reordered attributes may not be recognized.
- Unknown attributes are silently ignored, so misspellings do not produce diagnostics here.
- `derive` and `attribute` values are stored as raw strings, so validation is deferred to generated Rust compilation.
- Visibility can be expressed through `private`, while `FieldVisibilityKind::from_str` also supports `crate`; parser support for all display values must be kept aligned with annotation syntax expectations.

## Test/Build Signals

There are no local tests in this file. Validation should come from bindgen tests using Doxygen/HTML comment annotations for opaque/hide/replaces/no-derive/accessor/visibility/constant/derive/attribute behavior and from generated Rust compilation.
