# Research: sources/rust-bindgen/bindgen/ir/comp.rs

## Purpose

This file defines bindgen's IR representation for compound C/C++ types: structs, classes, unions, fields, bitfields, methods, constructors, destructors, base classes, inner declarations, layout helpers, tracing, and opacity decisions. It is the main bridge between clang compound cursors and the later analyses/codegen that need structured type information.

## Important APIs/Data Structures

- `CompKind` distinguishes structs/classes from unions.
- `MethodKind` and `Method` represent constructors, destructors, static/normal/virtual methods, pure virtual state, signatures, and const qualification.
- `FieldMethods` abstracts common field access across raw fields, data members, and bitfields.
- `Field`, `FieldData`, `RawField`, `Bitfield`, `BitfieldUnit`, and `CompFields` model fields before and after bitfield allocation.
- `BaseKind` and `Base` represent inheritance and decide whether a base requires Rust storage.
- `CompInfo` stores the full compound body: fields, template params, methods, constructors, destructor, bases, inner types/vars, virtual/destructor flags, packing/unknown attributes, and forward-declaration state.

## Control Flow

Parsing starts in `CompInfo::from_ty`. It finds the appropriate clang declaration cursor, determines compound kind, initializes forward-declaration status, then visits children. Field declarations become `RawField`s with type IDs, comments, annotations, bit widths, visibility, and offsets. Nested types and vars are parsed and stored as inner declarations. Base specifiers create `Base` records and update virtual-method state for virtual bases. Constructors, destructors, and methods are parsed as function items unless the class has template parameters. Template type and non-type parameters set template state, and attributes update packing or unknown-attribute flags.

After parsing, `compute_bitfield_units` calls `CompFields::compute_bitfield_units`, which groups consecutive raw bitfields into allocation units using field offsets, layouts, alignment, packing, and Itanium ABI-inspired rules. `assign_field_names` applies callback-based renames, generates names for anonymous fields, and assigns getter/setter names for named bitfields while avoiding method-name collisions. Layout helpers compute fallback union layout, detect flexible array members, detect packing, and determine Rust-union eligibility.

Tracing visits template parameter definitions, inner items, methods, destructor/constructor signatures, and, when not opaque, bases and fields. Opacity checks force opaque output for non-type template params, unevaluable bitfields, bitfield allocation errors, and bitfields wider than their storage type.

## Dependencies

This file depends on many IR modules: analysis `Sizedness`, `Annotations`, context IDs, dot attributes, `Item`/`IsOpaque`, `Layout`, `TemplateParameters`, traversal `Trace`, type constants, and derive-copy lookup. It also uses clang cursor/type wrappers and `clang_sys` cursor kinds, codegen `align_to`, callback `FieldInfo`, parse errors, `NonCopyUnionStyle`, `itertools::Itertools`, standard `cmp`, `io`, and `mem`.

## Integration Points

`CompInfo` is consumed by analysis modules for fields, bases, vtables, destructors, sizedness, floats, type-parameter arrays, template usage, and derivability. Codegen uses field lists, bitfield units, methods, constructors/destructors, base storage decisions, Rust-union eligibility, packing information, dot attributes, comments, annotations, and flexible array detection. Parser integration goes through `Item::from_ty_or_ref`, `Item::parse`, and clang cursor traversal.

## Risks

- Bitfield allocation is reverse-engineered and explicitly incomplete for Microsoft ABI, wide bitfields, and some packing behavior.
- If a bitfield type layout is unavailable, the compound becomes opaque; this is safe but can reduce binding fidelity.
- Method parsing is skipped for templated classes to avoid invalid monomorphizations, which can omit callable-looking methods from generated bindings.
- Anonymous struct/field detection depends on clang AST ordering and typedef matching.
- `fields()` panics if bitfield units have not been computed, so parse/finalization order is important.
- Rust-union eligibility combines target options, copy derivability, layout size, and non-copy union style; changes in any dependency can alter generated representation.

## Test/Build Signals

There are no local unit tests in this file. High-value validation is the bindgen integration suite for structs, unions, C++ classes, virtual bases, destructors, bitfields, packed structs, anonymous fields, nested types, static members, flexible array members, field renaming callbacks, comments/annotations, and generated Rust layout tests.
