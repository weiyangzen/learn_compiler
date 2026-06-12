# Research: sources/rust-bindgen/bindgen/codegen/mod.rs

## Purpose

This module is the central Rust binding emitter for bindgen's IR. It converts modules, variables, types, compounds, enums, functions, methods, Objective-C interfaces, and template instantiations into `proc_macro2::TokenStream`s, then applies optional postprocessing before returning generated Rust tokens plus the finalized `BindgenOptions`.

It also coordinates support-item insertion for generated helper types, static wrapper serialization, dynamic library bindings, layout tests, derive decisions, field visibility/accessors, ABI diagnostics, and type-conversion fallback to opaque blobs.

## Important APIs and Data Structures

- `pub enum CodegenError` carries serialization and IO failures, especially from static wrapper source generation.
- `CodegenResult<'a>` is the mutable accumulation state for emitted tokens. It tracks generated items, dynamic items, seen item/function/variable names, overload counters, helper-type flags, and `items_to_serialize` for static wrappers.
- `trait CodeGenerator` is the internal dispatch API implemented by `Item`, `Module`, `Var`, `Type`, `TemplateInstantiation`, `CompInfo`, `Enum`, `Function`, `ObjCInterface`, and `Vtable`.
- `trait FieldCodegen` emits compound fields, bitfield units, and individual bitfield accessors.
- `DerivableTraits` is a bitflag set used by `derives_of_item` and emitted derive attributes.
- `EnumVariation`, `MacroTypeVariation`, `AliasVariation`, and `NonCopyUnionStyle` are public option-facing enums with `Display` and `FromStr` implementations.
- `EnumBuilder` and `EnumBuilderKind` encapsulate generation of rustified enums, newtype enums, global const enums, and module-const enums.
- `TryToOpaque`, `ToOpaque`, `TryToRustTy`, `TryToRustTyOrOpaque`, and `ToRustTyOrOpaque` form the conversion/fallback stack from bindgen IR to Rust `syn::Type`.
- `utils` contains helper emission and conversion routines such as `serialize_items`, `wrap_as_variadic_fn`, helper-type prepends, function signature conversion, primitive typedef mapping, symbol-name mangling checks, and discovered-item callback dispatch.

## Control Flow

The public entry point is `codegen(context)`. It runs inside `BindgenContext::gen`, initializes `CodegenResult`, optionally emits IR/debug graph output and depfiles, dispatches code generation from the root module, appends dynamic-library support if configured, writes any static-wrapper C/C++ source through `utils::serialize_items`, and finally calls `postprocessing::postprocessing`.

`Item::codegen` first calls `process_before_codegen`, which filters disabled, blocklisted, or already-generated items. It then dispatches by `ItemKind`. `Module::codegen` recursively emits children, optionally wraps them in Rust modules for C++ namespaces, injects module lines, and prepends required helper types at the root based on flags recorded in `CodegenResult`.

`Var::codegen` splits constants from extern statics. Constants are emitted as `pub const`, with special string/CStr handling. Non-constant globals are emitted as `extern "C"` statics or registered with `DynamicItems`.

`Type::codegen` skips primitive/reference-only kinds, emits aliases/newtypes/block pointers/compounds/enums/Objective-C interfaces, and carefully avoids aliases that would duplicate typedef-struct combos or built-in typedefs. Alias emission also drives discovered-item callbacks, custom derives, custom attributes, and newtype field attributes.

`CompInfo::codegen` is the largest path. It computes opacity, layout, packing, explicit alignment, template generics, flexible-array generics, fields, bitfield methods, base/vtable fields, padding, derives, manual `Clone`/`Default`/`Debug`/`PartialEq` impls, layout tests, constructors/destructors/method wrappers, and helper implementations for flexible-array DSTs.

`Enum::codegen` determines the enum variation and integer representation, builds variants through `EnumBuilder`, handles duplicate variant values and forced constification, emits discovered-item callbacks, and emits the final enum/newtype/const module tokens.

`Function::codegen` filters unsupported internal/template/pure-virtual/unsupported-ABI cases, deduplicates symbols, handles overload suffixes and link-name attributes, emits extern functions, registers dynamic functions, and records static wrappers for C/C++ serialization.

## Dependencies

The module depends heavily on bindgen IR modules: `ir::context`, `ir::item`, `ir::ty`, `ir::comp`, `ir::enum_ty`, `ir::function`, `ir::module`, `ir::objc`, `ir::template`, `ir::layout`, and analysis/derive traits. It uses `helpers`, `impl_debug`, `impl_partialeq`, `dyngen`, `serialize`, `struct_layout`, and `postprocessing` sibling modules.

External crates and standard APIs include `proc_macro2`, `quote`, `syn`, `bitflags`, `std::cell::Cell`, collections, `CStr`, formatting, IO/path logic inside `utils`, and logging macros.

## Integration Points

- `BindgenOptions` controls nearly every branch: namespaces, codegen config, derives, layout tests, dynamic libraries, static wrappers, Rust feature gates, visibility, callbacks, ObjC/block support, enum/alias styles, depfiles, and postprocessing passes.
- Callback integration appears through `call_discovered_item_callback`, field visibility callbacks, custom derive/attribute callbacks, field attribute callbacks, and experimental variadic wrapper callbacks.
- `struct_layout::StructLayoutTracker` is the stateful layout partner for compound field emission.
- `serialize::CSerialize` writes wrapper source for `--wrap-static-fns`.
- `dyngen::DynamicItems` receives dynamically loaded vars/functions.
- `diagnostics` is used under the `experimental` feature to emit rich warnings for unsupported ABIs and static variadic wrapper failures.
- `postprocessing` receives the final token list and may reparse/sort/merge items with `syn`.

## Risks

- The module is option-dense; small option changes can alter symbol names, visibility, layout, helper imports, and generated API shape.
- Layout logic is delicate around packed structs, alignas, bitfields, unions, flexible array members, opaque types, and target pointer size.
- Many branches use `unwrap`, `expect`, or `panic` on invariants such as generated Rust parseability, valid callback attribute syntax, resolved type refs, and valid function signatures.
- Static wrapper serialization only supports a subset of types and functions; unsupported kinds return `CodegenError::Serialize`.
- Duplicate symbol and overload handling is name-based and must remain coordinated with link-name/mangling behavior.
- Experimental diagnostics and variadic wrapper behavior are feature-gated, so behavior differs across builds.
- The generated unsafe code wrappers rely on correct ABI, layout, pointer, and `wrap_unsafe_ops` decisions.

## Test/Build Signals

- Layout test generation is built into `CompInfo::codegen` and `TemplateInstantiation::codegen`; these become either const assertions when `offset_of` is available or `#[test]` functions.
- ABI failures and static variadic wrapper limitations are logged, and richer diagnostics are emitted when the `experimental` feature and `emit_diagnostics` are enabled.
- Static wrapper generation writes a C or C++ source file and can fail with `CodegenError::Io` or `Serialize`.
- The module's syntax correctness depends on token streams being parseable by later stages and by the Rust compiler; callback-provided attributes are parsed immediately and panic on invalid syntax.
- Helper modules such as `bitfield_unit_tests`, `impl_debug`, `impl_partialeq`, and `struct_layout` provide focused test signals for generated helper behavior and layout tracking.
