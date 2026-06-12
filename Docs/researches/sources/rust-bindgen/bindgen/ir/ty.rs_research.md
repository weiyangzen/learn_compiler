# Research: sources/rust-bindgen/bindgen/ir/ty.rs

## Purpose

This file defines bindgen's intermediate representation for C, C++, and Objective-C types. It owns the `Type` wrapper, the `TypeKind` enum for all supported type categories, conversion from Clang types into bindgen IR, layout and canonicalization helpers, template-parameter integration, opacity checks, dot graph attributes, and traversal edges from a type to the items it references.

The file is a central parser boundary: `Type::from_clang_ty` translates many `clang_sys::CXType_*` and `CXCursor_*` combinations into bindgen's internal type graph while preserving enough delayed references to handle forward declarations, templates, aliases, pointers, and incomplete constructs.

## Important APIs and Data Structures

- `Type { name, layout, kind, is_const }` stores optional Rust-visible name, optional ABI layout, the concrete `TypeKind`, and const qualification.
- `RUST_DERIVE_IN_ARRAY_LIMIT` records Rust's common-trait array derive limit used by codegen decisions elsewhere.
- `FloatKind` represents `_Float16`, `float`, `double`, `long double`, and `__float128`.
- `TypeKind` covers `Void`, `NullPtr`, `Comp`, `Opaque`, integer and float kinds, `Complex`, aliases, template aliases, vectors, arrays, functions, enums, pointers, block pointers, references, template instantiations, unresolved and resolved type references, template parameters, and Objective-C types.
- Query helpers such as `is_comp`, `is_union`, `is_template_instantiation`, `is_function`, `is_enum`, `is_void`, `is_integer`, `as_integer`, `is_const`, `is_unresolved_ref`, and `is_incomplete_array` make later IR and codegen logic concise.
- `layout(ctx)` computes direct or derived layout, including compound layouts, incomplete arrays, pointers, and resolved type references.
- `safe_canonical_type(ctx)` follows aliases, resolved type refs, template aliases, and template instantiations to find the canonical type when possible.
- `sanitized_name(ctx)` produces safe names for named types and synthetic pointer/reference/array names.
- `Type::from_clang_ty` is the main Clang-to-IR conversion function.
- `Trace for Type` emits dependency edges used by the traversal subsystem.

## Control Flow

`Type::from_clang_ty` first asks the context whether the incoming Clang type is already known as a builtin or resolved type. If so, it returns `ParseResult::AlreadyResolved`. Otherwise it computes layout, declaration cursor, anonymity, candidate name, canonical type, and possible Objective-C cursor adjustments.

It then handles high-priority special cases: Objective-C generic template parameters may be renamed to `id`; partial template specializations are made opaque with a warning; template references or instantiated template arguments become `TemplateInstantiation` when possible.

The main match on `ty.kind()` performs the conversion. It recurses into canonical types for usable unexposed and auto types, guesses function signatures for unexposed function pointers, creates compound info for records and class templates, manually unwraps type alias templates, resolves `TypeRef` and `TemplateRef` cursors, and maps pointer/reference/array/function/typedef/enum/record/vector/atomic/elaborated/Objective-C cases into matching `TypeKind` variants. Unsupported or dependent cases return `ParseError::Continue` or `ParseError::Recurse`.

After kind selection, the function removes empty names, computes constness including const array elements, and returns `ParseResult::New` with the canonical declaration cursor.

The `Trace` implementation skips special stdint names because codegen handles them directly. For reference-bearing variants it emits `TypeReference`; template aliases also emit `TemplateParameterDefinition`; template instantiations, compound types, function signatures, enum reprs, unresolved refs with parents, and Objective-C interfaces delegate to their own trace logic.

## Dependencies

This file depends heavily on sibling IR modules: `CompInfo`, `BindgenContext`, `ItemId`, `TypeId`, `DotAttributes`, `Enum`, `FunctionSig`, `Item`, `Layout`, `ObjCInterface`, `TemplateInstantiation`, and template traits. It uses `clang` wrappers, raw `clang_sys` constants, and parse result/error types. Runtime behavior depends on many `BindgenContext` services: builtin lookup, current parse stack, item/type resolution, target pointer size, options, stdint recognition, and item construction through `Item::from_ty*`.

## Integration Points

`Type` is consumed by codegen, layout tests, allowlisting, dot graph output, template analysis, and variable/function/compound parsing. `Type::from_clang_ty` is called by `Item` construction paths to build the item graph from Clang cursors. `IsOpaque`, `AsTemplateParam`, `TemplateParameters`, and `Trace` implementations make type nodes participate in shared IR protocols.

The file also exposes `IntKind` by re-exporting `super::int::IntKind`, making integer kind decisions available from the type module. Objective-C, C++, C array, template alias, and Clang fallback behavior in this file directly shapes user-visible generated bindings.

## Risks

- `from_clang_ty` is branch-heavy and relies on Clang behavior that can vary by version and language mode; unsupported or misdetected cases may silently become opaque or skipped.
- The pointer layout fallback uses target pointer size directly and is explicitly called a hack for anonymous union templates.
- Some paths use `expect`, `unwrap`, or assertions when Clang is assumed to provide valid pointee, element, typedef, or referenced types.
- The typedef self-reference guard turns self-referential aliases into opaque types, which avoids recursion but can reduce fidelity.
- Name sanitization only replaces selected characters for invalid identifiers; other invalid forms rely on `clang::is_valid_identifier` and may still be semantically awkward after replacement.
- Trace edge kinds must stay aligned with traversal filtering; wrong edge categorization can affect allowlisting and codegen reachability.

## Test and Build Signals

This file includes unit tests for `is_invalid_type_param`, covering valid identifiers, invalid starts and characters, unnamed type-parameter panic behavior, and empty names. Broader coverage is expected through bindgen's header-based tests for typedefs, records, function pointers, arrays, Objective-C, templates, aliases, and invalid or unexposed Clang types. A useful build signal is successful compilation with the supported feature combinations, because several branches are gated by Objective-C, diagnostics, and template-related code paths elsewhere.
