# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/private_fields.rs

## Purpose

Private fields and bitfields: public/private bitfield combinations, base classes, and inheritance cases use private storage plus generated accessors where allowed. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `__BindgenBitfieldUnit`, `PubPriv`, `PrivateBitFields`, `PublicBitFields`, `MixedBitFields`, `Base`, `InheritsPrivately`, `InheritsPublically`, and 5 more; unions: `WithAnonUnion__bindgen_ty_1`; public functions/methods: `get_bit`, `raw_get_bit`, `set_bit`, `raw_set_bit`, `get`, `raw_get`, `set`, `raw_set`, and 19 more; representation attributes: `repr(C)`; Several generated `Default` impls use zero-initialization, which is part of the expected bindgen shape for plain layout structs.

## Control Flow

Bitfield access flows through generated helpers: compute byte and bit offsets, account for target endianness, mask or merge the requested width, and expose both reference-based and raw-pointer variants. Compile-time control flow is dominated by const layout assertions that fail compilation if size, alignment, or field offsets drift from the source ABI. Default construction allocates uninitialized storage, zero-fills the complete object, and assumes initialization, matching bindgen expectations for C-compatible POD layouts.

## Dependencies

`std::os::raw` C integer and character aliases; `MaybeUninit` and zero-fill default constructors; bindgen-generated `__BindgenBitfieldUnit` bit storage helpers; compile-time `size_of`, `align_of`, and `offset_of!` layout checks.

## Integration Points

Feeds bindgen expectation tests that compare generated Rust layout, accessor names, and assertion constants against this checked-in output.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime. Bitfield correctness is sensitive to target endianness, storage width, packing, and raw-pointer alignment.

## Test/Build Signals

Const layout assertions provide immediate compile-fail signals for size, alignment, specialization size, or offset drift. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings. Bitfield helper methods type-check across endian branches and const-generic accessors.
