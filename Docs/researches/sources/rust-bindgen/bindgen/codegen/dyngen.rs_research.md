# Research: sources/rust-bindgen/bindgen/codegen/dyngen.rs

## Purpose
`dyngen.rs` builds token streams for bindgen's dynamic loading output. It accumulates generated struct members, constructors, and wrapper methods for functions and variables resolved at runtime through `libloading`.

## Important APIs/Data Structures
- `DynamicItems` stores four token lists: `struct_members`, `struct_implementation`, `constructor_inits`, and `init_fields`.
- `DynamicItems::get_tokens()` emits the final library wrapper struct and its `new()`/`from_library()` constructors.
- `push_func()` registers one dynamically loaded function symbol, including signature, optional/required behavior, wrapper method, and constructor lookup.
- `push_var()` registers one dynamically loaded variable symbol and accessor method.
- Inputs include `Ident`, symbol names, `ClangAbi`, argument/return token streams, attributes, and `BindgenContext` options.

## Control Flow
Codegen creates a `DynamicItems`, pushes functions and variables as they are encountered, then calls `get_tokens()` to emit the wrapper. Required symbols are stored directly and use `?` during construction; optional symbols are stored as `Result<..., libloading::Error>` and panic via `expect` only when accessed. Non-variadic functions get convenience methods that call the loaded function pointer. Variadic functions expose the pointer field but avoid generating a Rust wrapper call. When `wrap_unsafe_ops` is enabled, unsafe operations are wrapped in explicit `unsafe {}` blocks inside generated unsafe functions.

## Dependencies
- Depends on `proc_macro2` token and identifier types plus `quote!`.
- Uses `BindgenContext` for options such as `wrap_unsafe_ops`.
- Uses `ClangAbi` to emit `unsafe extern <abi> fn` signatures.
- Uses `codegen::helpers::ast_ty::cstr_expr()` to produce NUL-terminated byte-string symbols for `libloading::Library::get`.

## Integration Points
- Integrated with bindgen options for dynamic library binding generation and required/optional symbol semantics.
- Generated output depends on the downstream crate having `libloading` available in the expected path.
- Function and variable discovery elsewhere in codegen call `push_func()` and `push_var()` to populate a single library wrapper type.

## Risks
- Optional symbol accessors panic if called when loading failed, so generated APIs defer some errors to use sites.
- Variadic functions lack wrapper methods because Rust cannot safely mirror arbitrary C variadic calls here.
- Symbol names must match the dynamic library exactly; C string generation appends NUL but does not validate library contents.
- Unsafe operation wrapping must stay synchronized with Rust edition/lint expectations for generated unsafe functions.

## Test/Build Signals
- Expectation tests under dynamic-loading fixtures validate generated token output.
- `Builder::command_line_flags()` roundtrip tests help ensure dynamic-loading options remain CLI-reconstructible.
- Compile-time failures in generated bindings usually indicate missing `libloading`, bad ABI tokens, or invalid wrapper signatures.
