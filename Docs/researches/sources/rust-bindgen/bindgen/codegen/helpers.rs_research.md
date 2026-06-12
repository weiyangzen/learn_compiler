# Research: sources/rust-bindgen/bindgen/codegen/helpers.rs

## Purpose
`helpers.rs` contains reusable code-generation helpers that produce attributes, Rust type syntax, opaque blob storage, bitfield unit types, literal expressions, and function argument identifiers without requiring macro expansion.

## Important APIs/Data Structures
- `attributes` module emits token streams for `repr`, `derive`, `inline`, `must_use`, `non_exhaustive`, `doc`, and `link_name`.
- `blob()` chooses an opaque storage Rust type from a `Layout`, alignment, namespace settings, and FFI-safety needs.
- `integer_type()` maps a layout size to a known Rust integer type.
- `BITFIELD_UNIT` and `bitfield_unit()` produce `__BindgenBitfieldUnit<[u8; size]>` types with optional `root::` qualification.
- `ast_ty` maps internal integer and float kinds to Rust `syn::Type`s and builds literal token streams for ints, uints, C strings, floats, and argument names.

## Control Flow
Attribute helpers parse or construct token streams for emitted Rust attributes. `blob()` first tries compact integer-array storage for alignments up to 4, otherwise requests generation of an appropriately aligned opaque array helper and returns the namespaced type. Type helpers consult `BindgenContext` options such as `ctypes_prefix`, `use_core`, `enable_cxx_namespaces`, `convert_floats`, and Rust feature support. Literal helpers avoid unwanted suffixes, handle NaN/infinity specially, and synthesize names for unnamed function arguments.

## Dependencies
- Depends on `proc_macro2`, `quote`, `syn`, and standard string parsing.
- Uses `BindgenContext`, `Layout`, `FunctionSig`, `IntKind`, `FloatKind`, and `RUST_DERIVE_IN_ARRAY_LIMIT` from bindgen IR.
- Calls context side-effect methods such as `generated_opaque_array()` and `generated_bindgen_float16()` when helper support types must be emitted.

## Integration Points
- Shared by struct, enum, function, dynamic loading, and bitfield codegen modules.
- Centralizes C type mapping for `ctypes_prefix`, `std::os::raw`, and `core::ffi` output.
- Provides symbol byte-string generation for dynamic loading and link-name attributes for extern items.
- Opaque blob and bitfield helpers coordinate with generated support-type emission.

## Risks
- Incorrect layout-to-type mapping can produce ABI-incompatible opaque storage.
- `TokenStream::from_str(...).unwrap()` assumes internally supplied attribute strings are valid Rust syntax.
- Floating-point literal handling is partial for unusual non-finite cases beyond NaN and infinity.
- Type mapping is option-sensitive, so changes to `use_core`, `ctypes_prefix`, or Rust feature detection can alter generated public API.

## Test/Build Signals
- Expectation tests reveal changes in emitted attributes, raw C type paths, opaque arrays, float/int literal syntax, and bitfield unit types.
- Dynamic loading tests exercise `cstr_expr()`.
- no-std/core configurations exercise `use_core` and `core::ffi` branches.
