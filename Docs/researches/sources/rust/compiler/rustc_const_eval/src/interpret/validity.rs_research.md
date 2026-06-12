# Research: sources/rust/compiler/rustc_const_eval/src/interpret/validity.rs

## Purpose

`validity.rs` is the interpreter's value-validity engine. It recursively checks whether bits in a place satisfy Rust and CTFE validity invariants, produces diagnostic paths into invalid values, optionally recurses through references, and can reset provenance and padding to model typed copies.

## Important APIs/Data Structures

- Diagnostic types include `PathElem`, `Path`, `ValidationErrorKind`, `PtrKind`, and `ExpectedKind`.
- `CtfeValidationMode` distinguishes `Static`, `Promoted`, and `Const` validation rules.
- `RefTracking` records references to recursively validate without infinite loops.
- `RangeSet` tracks byte ranges containing real data so padding can be reset.
- `ValidityVisitor` implements `ValueVisitor` over `PlaceTy`.
- Public interpreter entrypoints are `InterpCx::validate_operand`, `const_validate_operand`, and the internal `validate_operand_internal`.

## Control Flow

Validation builds a `ValidityVisitor` with the root path, CTFE mode, reference tracking, provenance-reset mode, and optional data-byte tracking. The visitor first handles primitives such as booleans, chars, raw pointers, references, boxes, function pointers, strings, arrays, slices, pattern types, and `MaybeDangling`; otherwise it walks fields and enum variants through `ValueVisitor`. References and boxes are checked for metadata, dereferenceability, alignment, non-nullness, inhabited pointees, CTFE mutability rules, and optional recursive tracking. After traversal, layout scalar validity and uninhabited types are checked, then padding is cleared if requested.

## Dependencies

This file depends on interpreter memory, pointer, provenance, layout, and error types; `rustc_abi` layout representations; `rustc_middle` type/layout APIs; HIR metadata for closure captures and static kinds; `FxHashSet` for recursion tracking; and the `enter_trace_span!` macro.

## Integration Points

It is called by const interning/evaluation, Miri-style runtime validation, validity-requirement helpers, and paths that need scalar layout validation. It also plugs into dyn-trait vtable checks via `get_ptr_vtable_ty` and `ValueVisitor` dyn traversal.

## Risks

The code is dense and correctness-sensitive: missing a primitive/layout case can permit invalid values or cause ICEs; overly strict CTFE rules can reject valid constants. Recursive reference validation must avoid cycles and must preserve diagnostics. Padding/provenance reset mutates memory, so it is only safe when the caller requested typed-copy semantics.

## Test/Build Signals

Build signals include matching all `ty::TyKind`, `BackendRepr`, `FieldsShape`, and `Variants` cases. Runtime signals are Miri and rustc UI tests for invalid booleans/chars/tags, dangling references, invalid wide metadata, `UnsafeCell` in constants, function pointers, pattern types, and padding/provenance behavior.
