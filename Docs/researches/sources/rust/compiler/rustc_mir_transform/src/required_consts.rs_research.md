# Research: sources/rust/compiler/rustc_mir_transform/src/required_consts.rs

## Purpose
`required_consts.rs` computes the list of constants in a body that must be evaluated because failure cannot be ignored.

## Important APIs/Data Structures
The main type is `RequiredConstsVisitor<'tcx>`, holding `Vec<ConstOperand<'tcx>>`. The public entry point is `compute_required_consts(body: &mut Body<'tcx>)`.

## Control Flow
`compute_required_consts` initializes the visitor, walks basic blocks in reverse postorder, and stores the collected vector with `body.set_required_consts`. `visit_const_operand` pushes any operand whose `const_.is_required_const()` returns true.

## Dependencies
The file depends on MIR `Body`, `ConstOperand`, `Location`, traversal helpers, and the standard MIR `Visitor` trait.

## Integration Points
The computed `required_consts` list is consumed by const evaluation and later MIR consumers. Constant promotion also constructs required-const lists for promoted bodies and may add promoted call constants to the parent body.

## Risks
Missing a required const can suppress a compile-time evaluation failure. Over-collection can force evaluation too eagerly. Traversal order is reverse postorder, so downstream expectations should not assume source order beyond this implementation.

## Test/Build Signals
Signals include const-eval diagnostics for required constants, MIR dumps containing required const metadata, and promotion tests involving fallible promoted calls.
