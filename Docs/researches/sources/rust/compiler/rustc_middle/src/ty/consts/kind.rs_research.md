# Research: sources/rust/compiler/rustc_middle/src/ty/consts/kind.rs

## Purpose

`ty/consts/kind.rs` defines type-system expression constants used to represent unevaluated const expressions such as binary operations, unary operations, calls, and casts inside `ConstKind::Expr`.

## Important APIs/Data Structures

`ExprKind` has `Binop`, `UnOp`, `FunctionCall`, and `Cast` variants. `Expr<'tcx>` stores the kind plus a packed `GenericArgsRef<'tcx>` argument list. Constructors and accessors include `new_binop`/`binop_args`, `new_unop`/`unop_args`, `new_call`/`call_args`, `new_cast`/`cast_args`, `new`, and `args`. The type implements `rustc_type_ir::inherent::ExprConst`.

## Control Flow

Each constructor packs required types and constants into generic args in a fixed order. Each accessor asserts the expected `ExprKind`, destructures the argument slice, converts generic args back to `Ty` or `Const`, and bugs on an invalid arity. Function calls pack the function type and function const first, followed by argument constants.

## Dependencies

The file depends on MIR `BinOp` and `UnOp`, abstract const `CastKind`, `Const`, `Ty`, `TyCtxt`, generic args, and type-ir expression-constant traits.

## Integration Points

Expression constants are created by abstract const and const-generic machinery, then folded, encoded, solved, or evaluated through the generic constant infrastructure. `ty/consts.rs` interns `ConstKind::Expr` values that wrap these expressions.

## Risks

The argument ordering is an implicit ABI inside the compiler; constructors and accessors must remain paired. Accessors panic on mismatched kind or arity, so callers must preserve expression kind invariants. Adding expression forms requires type folding, encoding, evaluation, and solver support elsewhere.

## Test/Build Signals

Build signals include size assertion and type-ir trait compatibility. Test signals should cover const generic binops/unops/calls/casts, argument packing and unpacking, folding through expression args, metadata encoding, and diagnostics for invalid generic const expressions.
