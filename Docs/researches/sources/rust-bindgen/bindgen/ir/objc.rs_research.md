# Research: sources/rust-bindgen/bindgen/ir/objc.rs

## Purpose
`objc.rs` models Objective-C interfaces, protocols, categories, inheritance/conformance, template-like parameters, and methods in bindgen's IR. It adapts Objective-C method selectors into Rust-callable names and token streams.

## Important APIs/data structures
- `ObjCInterface` stores name, optional category, protocol flag, template parameter names, conformed protocol item IDs, optional parent class ID, instance methods, and class methods.
- `ObjCMethod` stores original selector name, Rust-converted method name, `FunctionSig`, and class-method flag.
- `ObjCInterface::from_ty` parses interface/protocol/category cursors.
- `ObjCMethod::format_method_call` builds selector syntax tokens for `msg_send!`-style calls.
- `Trace for ObjCInterface` traces method signatures and protocol conformance edges.

## Control flow
- `from_ty` initializes an interface from cursor spelling, marks protocols, then visits children.
- Category declarations use `ObjCClassRef` to replace the interface name and store category name.
- Protocol references search existing context items for matching protocol interface types and record conformance IDs.
- Instance/class method cursors are parsed into `FunctionSig` values and stored in the correct method vector.
- Template type parameter cursors append template names; superclass refs resolve parent class item IDs.
- `format_method_call` splits Objective-C selectors on `:`, sanitizes selector parts into Rust identifiers, validates argument count, extracts argument variable names from token strings, and emits selector tokens.

## Dependencies
This file depends on `BindgenContext`, `ItemId`, `FunctionSig`, `Item`, `Trace`, `TypeKind`, Clang wrappers, `clang_sys` Objective-C cursor constants, and `proc_macro2`/`syn`/`quote` token utilities.

## Integration points
- `TypeKind::ObjCInterface` stores `ObjCInterface`.
- Function signature parsing is shared with C/C++ functions.
- Codegen queries interface names, Rust names, protocol/category flags, method lists, class method lists, and formatted method calls.
- Traversal/analysis sees method signature type dependencies and protocol conformance through `Trace`.

## Risks
- Protocol conformance resolution scans already parsed items by generated protocol name, so ordering and naming conventions matter.
- `format_method_call` extracts argument names by converting token streams to strings and splitting on spaces, which is fragile for complex patterns.
- Identifier sanitization handles keywords but can still panic if selector pieces cannot be parsed.
- Objective-C category/protocol/class naming prefixes (`I`/`P`) are baked into `rust_name` and matching logic.

## Test/build signals
- There are no local tests.
- Compileable generated Objective-C bindings, correct `msg_send!` selectors, protocol conformance edges, and category naming are the primary validation signals.
