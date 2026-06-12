# Research: sources/rust-bindgen/bindgen/ir/function.rs

## Purpose
`function.rs` models C/C++ functions, methods, function signatures, linkage, and ABIs. It parses Clang function/method cursors into IR items, constructs function pointer signatures, handles method receivers, detects attributes, and exposes ABI information for codegen.

## Important APIs/data structures
- `FunctionKind` distinguishes free functions from C++ methods with `MethodKind`.
- `Linkage` records external versus internal linkage.
- `Function` stores generated name, optional mangled and link names, signature `TypeId`, kind, and linkage.
- `Abi` is the Rust-known ABI enum with `FromStr`, `Display`, and `ToTokens`.
- `ClangAbi` wraps either a known Rust ABI or an unknown `CXCallingConv`.
- `FunctionSig` stores name, return type, named argument types, variadic/divergent/must-use flags, and ABI.
- `cursor_mangling` centralizes mangled-name lookup and Itanium destructor adjustment.

## Control flow
- `FunctionKind::from_cursor` maps function, constructor, destructor, and C++ method cursors, preserving virtual/pure/static/destructor details.
- `FunctionSig::from_ty` skips unsupported templates/operators, collects arguments from type/cursor data or child `ParmDecl`s, detects must-use/noreturn attributes, injects `this` receiver parameters for methods, resolves return type, determines calling convention, and returns a signature.
- `Function::parse` filters cursor kind, visibility, private access, linkage, inline/deleted function options, parses the signature via `Item::from_ty`, adjusts destructor names, applies callback name/link-name overrides, records mangling, and returns a new function item.
- `FunctionSig::abi` applies regex-based ABI overrides and rejects ABIs unsupported by selected Rust features.
- `Trace for FunctionSig` visits return and parameter type IDs.

## Dependencies
The file depends on `MethodKind`, `BindgenContext`, `TypeId`, `DotAttributes`, `Item`, traversal traits, `TypeKind`, callbacks, Clang ABI/attribute wrappers, parse traits, `clang_sys`, `quote`, I/O, and `FromStr`.

## Integration points
- `Item::parse` tries `Function::parse` before type parsing to avoid misclassifying function declarations as types.
- Function signatures are represented as type items and referenced by `Function::signature`.
- C++ compound type code stores method/constructor/destructor IDs that refer back to `Function` items.
- Codegen uses names, mangling/link names, linkage, method kind, argument/return types, ABI, variadic and divergent flags.
- Objective-C parsing reuses `FunctionSig::from_ty` for methods.

## Risks
- ABI support depends on Rust feature flags; unsupported ABI lookup returns codegen errors.
- `cursor_mangling` handles known libclang/Itanium destructor quirks but remains ABI-sensitive.
- Receiver injection for methods depends on Clang semantic parent data and can parse the class while it is still incomplete.
- Noreturn detection includes a spelling-based fallback for attributes outside parentheses, which is fragile.
- Function pointer trait derivation is limited to 12 parameters and only C or unknown ABI.

## Test/build signals
- There are no local unit tests.
- Regression signals include generated extern blocks compiling, method receiver correctness, wrapper generation for static inline functions, ABI override behavior, virtual/destructor method generation, and trait derives for function pointer fields.
