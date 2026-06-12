# Research: sources/rust/compiler/rustc_mir_transform/src/simplify_branches.rs

## Purpose
`simplify_branches.rs` implements `SimplifyConstCondition`, an optional pass that replaces branches/asserts/assumes whose condition is statically known with simpler MIR.

## Important APIs/Data Structures
The pass enum variants are `AfterInstSimplify`, `AfterConstProp`, and `Final`, each with a distinct pass name. It uses `MirPatch`, `ConstOperand`, `Operand`, `StatementKind::Intrinsic`, `NonDivergingIntrinsic::Assume`, and `TerminatorKind::{SwitchInt, Assert, Goto, Unreachable}`.

## Control Flow
`run_pass` builds a patch and scans each block. It tracks whether the immediately preceding statement assigned a constant to a place, allowing branch operands that copy/move that place to be resolved. Known-true `assume` statements are nopped; known-false assumes patch the whole block terminator to `Unreachable`. Known `SwitchInt` discriminants become `Goto` to the selected target. Known successful `Assert` terminators become `Goto`.

## Dependencies
The pass depends on MIR constant evaluation helpers `try_eval_bool` and `try_eval_bits`, the body typing environment, and `MirPatch`.

## Integration Points
It is run at multiple pipeline points after instruction simplification, after const propagation, and final cleanup, where newly exposed constants can simplify control flow.

## Risks
The previous-statement place-constant shortcut is only sound because no statements intervene. Failed assertions are not removed here; only assertions already known to match `expected` become gotos. Unreachable patching clears statements via `MirPatch` terminator semantics.

## Test/Build Signals
Signals include MIR diffs for `if const`, `match const`, known asserts, `assume(false)`, and validation after patched terminators.
