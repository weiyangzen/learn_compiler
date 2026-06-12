# Research: sources/rust/compiler/rustc_type_ir/src/inherent.rs

## Purpose

`inherent.rs` defines traits that emulate rustc_middle inherent methods for interner-associated types. The file lets generic code call constructors, destructors, accessors, and semantic predicates on `I::Ty`, `I::Region`, `I::Const`, `I::GenericArg`, `I::Predicate`, and related values without knowing the concrete interner.

## Important APIs/Data Structures

- Core value traits: `Ty`, `Tys`, `Region`, `Const`, `ValueConst`, `ExprConst`, `GenericArg`, `Term`, and `GenericArgs`.
- Predicate traits: `Predicate`, `Clause`, and `Clauses`.
- Identity and item traits: `IntoKind`, `ParamLike`, `DefId`, `SpecificDefId`, `AdtDef`, `ParamEnv`, `Features`, `Span`, `Symbol`.
- Collection traits: `BoundExistentialPredicates`, `BoundVarKinds`, and `SliceLike`.
- Opaque and safety traits: `OpaqueTypeStorageEntries` and `Safety`.

## Control Flow

Most methods are contracts for downstream interners. The file also supplies default helper behavior: type classification (`is_ty_var`, `is_integral`, `is_known_rigid`), generic argument extraction, term extraction, alias-term conversion, predicate normalization gating, clause extraction, and slice helpers. `SpecificDefId` has a blanket impl for IDs that can convert to/from the generic `DefId`.

## Dependencies

The traits compose nearly every local subsystem: folding, visiting, relation, elaboration, upcasting, solver-sizedness/destructor metadata, `FieldInfo`, predicate kinds, and AST-level mutability. This module is intentionally imported as `rustc_type_ir::inherent::*` by interner-agnostic code.

## Integration Points

`Interner` in `interner.rs` binds all of these traits to concrete associated types. Other modules depend on them for allocation-free semantic operations: constructors in folding, flag extraction, fast rejection, predicate conversion, outlives collection, and alias manipulation.

## Risks

Because these traits are the compatibility layer between rustc and rust-analyzer, small signature changes can ripple widely. Default helpers may panic on wrong kinds (`expect_ty`, `expect_const`, `expect_region`) and must be called only after the appropriate category is known. `SliceLike` assumes copyable slice-backed data; violating that assumption would affect many hot paths.

## Test/Build Signals

The strongest signals are builds of all interner implementations, rust-analyzer integration, and trait solver tests that exercise generic args, clauses, dyn predicates, associated terms, ADT metadata, feature gates, and opaque storage. Compile errors from associated type bounds usually reveal contract drift quickly.
