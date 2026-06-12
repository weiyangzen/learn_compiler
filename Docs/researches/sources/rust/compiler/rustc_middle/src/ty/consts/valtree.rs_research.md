# Research: sources/rust/compiler/rustc_middle/src/ty/consts/valtree.rs

## Purpose
This file defines rustc_middle's interned valtree wrapper and the typed constant value representation built on top of it. A `ValTree<'tcx>` is the arena-interned form of `ty::ValTreeKind<TyCtxt<'tcx>>`, while `Value<'tcx>` pairs such a valtree with a `Ty<'tcx>` to represent an evaluated constant that can participate in type-level consts and pattern elaboration.

## Important APIs/Data Structures
- `ValTree<'tcx>` wraps `Interned<'tcx, ty::ValTreeKind<TyCtxt<'tcx>>>` and provides constructors for ZSTs, byte branches, scalar leaves, and arbitrary branch lists.
- `ValTreeKindExt::try_to_scalar` converts leaf valtrees to `Scalar::Int`.
- `ConstToValTreeResult<'tcx>` encodes three outcomes: successful valtree, valtree-incompatible type, or already-handled evaluation error.
- `Value<'tcx>` stores `ty: Ty<'tcx>` and `valtree: ValTree<'tcx>`.
- `Value` exposes typed extractors such as `try_to_bits`, `try_to_bool`, `try_to_target_usize`, `try_to_raw_bytes`, `try_to_leaf`, `try_to_branch`, and `destructure_adt_const`.

## Control Flow
Construction funnels through `TyCtxt::intern_valtree`: byte arrays become branch lists of `u8` constants, scalar integers become `Leaf`, and ZSTs reuse `tcx.consts.valtree_zst`. Extraction is intentionally split between panic-on-mismatch methods (`to_leaf`, `to_branch`) and fallible methods (`try_to_leaf`, `try_to_branch`). `try_to_bits` first checks the type kind, obtains the scalar leaf, normalizes the typing environment for layout, and converts the scalar using the target size. `try_to_raw_bytes` verifies the outer type is `&str`, slice, or array-compatible, then collects each branch const as a `u8` value into arena-backed bytes. ADT destructuring interprets enum constants as a discriminant branch followed by fields and non-enum ADTs as first-variant fields.

## Dependencies
The file depends on `rustc_abi` for `VariantIdx` and `FIRST_VARIANT`, `rustc_data_structures::intern::Interned`, HIR `Namespace`, MIR interpret `Scalar` and `ErrorHandled`, and the type context APIs in `crate::ty`. Pretty-printing uses `ty::tls::with`, `FmtPrinter`, and `PrettyPrinter`.

## Integration Points
`ValTree` integrates with `TyCtxt` interners from `ty/context.rs` through `intern_valtree`. `Value` implements `rustc_type_ir::inherent::ValueConst`, making it visible to generic type-ir code. Display uses TLS to recover the current `TyCtxt`, so these values are meant to be formatted inside an active compiler context. `destructure_adt_const` feeds later constant matching and pattern elaboration consumers.

## Risks
The branch layout is type-sensitive but not self-describing, so callers must pair valtrees with the correct `Ty`. Panic methods are appropriate only when the caller already proved the shape. `try_to_raw_bytes` accepts some aggregate-like types first and validates elements later; misuse will silently return `None`. Enum destructuring assumes the first field exists for enums and encodes a valid variant index.

## Test/Build Signals
Relevant signals are compiler tests involving const generics, ADT const patterns, byte string constants, `&str`/`[u8]` constants, and enum const matching. Build failures here typically surface as type-ir trait implementation errors, interner API mismatches, or MIR const-eval/pattern elaboration regressions.
