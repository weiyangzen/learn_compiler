# Research: sources/rust/compiler/rustc_public/src/unstable/convert/stable/abi.rs

## Purpose

`stable/abi.rs` converts rustc ABI, layout, and call-convention structures into stable `rustc_public::abi` representations.

## Important APIs and Data Structures

- Converts `VariantIdx`, `Endian`, `TyAndLayout`, `Layout`, `LayoutData`, `FnAbi`, `ArgAbi`, `CanonAbi`, and `PassMode`.
- Converts layout shapes: `FieldsShape`, `Variants`, `TagEncoding`, `BackendRepr`, `Scalar`, `Primitive`, `Integer`, `Float`, `WrappingRange`, `ReprFlags`, `IntegerType`, and `ReprOptions`.
- Uses `opaque(...)` for internal attributes and ABI details that are not fully modeled in stable IR.

## Control Flow

Most impls are structural mappings from rustc enum variants into stable enum variants. Layout handles are interned through `tables.layout_id(cx.lift(*self))`. Function ABI conversion asserts basic rustc invariants, then converts argument ABI, return ABI, fixed argument count, call convention, and variadic flag.

## Dependencies

The file depends on `rustc_abi`, `rustc_target::callconv`, `rustc_middle::ty`, bridge `Tables`, `CompilerCtxt`, stable ABI definitions, target size/endian types, and the stable type `VariantIdx`.

## Integration Points

Type APIs such as `Ty::layout()` and function ABI APIs consume these stable ABI shapes. MIR and type conversion modules use this layer when they encounter layouts, representation options, discriminants, or call ABI metadata.

## Risks

ABI conversion must track rustc enum growth closely. Several fields are intentionally opaque, so downstream tools cannot inspect all low-level backend attributes. Assertions in `FnAbi` conversion can panic if rustc invariants change or an unexpected ABI shape reaches this layer.

## Test and Build Signals

Build catches missing rustc enum variants. Useful runtime signals include converting layouts for primitives, ADTs, enums with niches, arrays, unions, multiple call conventions, variadic C calls, scalar pairs, indirect pass modes, and repr flags.
