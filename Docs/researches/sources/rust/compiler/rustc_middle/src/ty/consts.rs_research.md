# Research: sources/rust/compiler/rustc_middle/src/ty/consts.rs

## Purpose

`ty/consts.rs` defines the interned `ty::Const` handle and re-exports constant submodules for scalar integers, expression constants, literal conversion, and valtrees. It is the main typed-constant API used by the type system.

## Important APIs/Data Structures

`ConstKind<'tcx>` and `UnevaluatedConst<'tcx>` alias `rustc_type_ir` forms specialized to `TyCtxt`. `Const<'tcx>` wraps an interned `WithCachedTypeInfo<ConstKind<'tcx>>`. Constructors include `new`, `new_param`, `new_var`, `new_fresh`, `new_infer`, `new_bound`, `new_canonical_bound`, `new_placeholder`, `new_unevaluated`, `new_value`, `new_expr`, `new_error`, and error convenience helpers. Value helpers include `from_bits`, `zero_sized`, `from_bool`, `from_target_usize`, `to_value`, `try_to_value`, leaf/branch/scalar conversions, target-usize extraction, inference checks, and `walk`.

## Control Flow

Constructors intern constant kinds through `TyCtxt`, with unevaluated constants asserting argument compatibility. Error constructors create delayed bugs when no prior error exists. `from_bits` queries layout to determine the target size, builds a `ScalarInt`, wraps it in a valtree, and interns a value constant. Conversion methods panic for wrong kinds in strict variants or return `Option` in `try_*` variants. `is_trivially_wf` treats param, placeholder, and bound constants as trivially well formed.

## Dependencies

The module depends on `rustc_type_ir` constant kinds and flags, interned allocation, diagnostics, scalar values, valtrees, layout queries, typing environments, `Ty`, `TyCtxt`, and the sibling `int`, `kind`, `lit`, and `valtree` modules.

## Integration Points

`ty::Const` appears in generic arguments, array lengths, const generics, abstract consts, pattern constants, MIR constants, trait solving, type folding, and metadata encoding. The `rustc_type_ir::inherent::Const` implementation exposes it to generic type-ir algorithms.

## Risks

Many accessors intentionally do not normalize or evaluate constants, so callers must know whether unevaluated constants are possible. `from_bits` panics if layout is unavailable. Error constants must be tied to emitted diagnostics to avoid silent compiler bugs. Cached type flags must remain correct for folding and walking.

## Test/Build Signals

Build signals include type-ir trait compatibility and constant interning. Test signals should cover const generics, array lengths, unevaluated constants, value valtrees, bool/usize construction, ZST constants, error constants, type folding/walking over constants, and metadata round trips.
