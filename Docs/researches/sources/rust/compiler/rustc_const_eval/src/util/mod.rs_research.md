# Research: sources/rust/compiler/rustc_const_eval/src/util/mod.rs

## Purpose

`util/mod.rs` is the public aggregation point for const-eval utility modules and binary-operator homogeneity helpers.

## Important APIs/Data Structures

- Private modules: `alignment`, `check_validity_requirement`, `compare_types`, and `type_name`.
- Crate-visible module: `caller_location`.
- Re-exports include `place_unalignment`, `most_packed_projection`, `check_validity_requirement`, `validate_scalar_in_layout`, `relate_types`, `sub_types`, and `type_name`.
- `binop_left_homogeneous` and `binop_right_homogeneous` classify MIR binary operators by operand/result type homogeneity.

## Control Flow

The module simply declares child modules, re-exports the functions intended for other rustc crates or sibling modules, and uses `matches!` over `mir::BinOp` to identify operators whose left or right operand has the same type as the result.

## Dependencies

It depends on `rustc_middle::mir` for `BinOp` and on the listed sibling utility modules.

## Integration Points

Other const-eval, MIR, and validation code import utilities through this module rather than individual child files.

## Risks

Changing re-export visibility can break external crate users. The binary-operator classifications need to stay synchronized with MIR operator semantics, especially when new `BinOp` variants are added.

## Test/Build Signals

Build failures catch stale re-exports or new `BinOp` variants only if pattern coverage changes. Behavioral signals come from const-eval of binary operations, type relation users, alignment diagnostics, and validity requirement queries.
