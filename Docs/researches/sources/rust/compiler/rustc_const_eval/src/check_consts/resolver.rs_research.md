# Research: sources/rust/compiler/rustc_const_eval/src/check_consts/resolver.rs

## Purpose
This file implements the flow-sensitive MIR dataflow analysis that propagates a selected `Qualif` between locals. It complements the structural tests in `qualifs.rs` by tracking which locals currently hold qualified values and which locals have escaped through borrows or raw pointers.

## Important APIs/Data Structures
- `TransferFunction<'mir, 'tcx, Q>` is a MIR visitor that mutates a `State` for one qualification.
- `FlowSensitiveAnalysis<'mir, 'tcx, Q>` implements `rustc_mir_dataflow::Analysis`.
- `State` stores two `MixedBitSet<Local>` values: `qualif` for locals known to contain the qualification and `borrow` for locals whose address may have escaped and could be indirectly mutated.
- `assign_qualif_direct`, `apply_call_return_effect`, and `initialize_state` are the main state update helpers.

## Control Flow
The start block initializes arguments by classifying each argument type. Assignments classify their rvalue using `qualifs::in_rvalue`, then mark the destination local when the destination is direct. Moves can clear qualifications for `Qualif::IS_CLEARED_ON_MOVE` unless the local was previously borrowed. Taking a raw pointer, mutable reference, shared reference to non-`Freeze` data, or qualifying reborrow records both `qualif` and `borrow` for the base local. `StorageDead` clears both bits. Call return effects classify return places by type because callee internals are unavailable.

## Dependencies
The analysis uses MIR visitor APIs, MIR terminator edge modeling, `MixedBitSet`, `JoinSemiLattice`, and `DebugWithContext`. It depends directly on `ConstCx`, `Qualif`, and the structural helpers from `qualifs.rs`.

## Integration Points
Const checking instantiates `FlowSensitiveAnalysis` per qualification using `Qualif::ANALYSIS_NAME`. The dataflow engine queries `bottom_value`, `initialize_start_block`, primary statement/terminator effects, and call return effects. Debug output integrates with rustc MIR dataflow formatting.

## Risks
Indirect mutation is intentionally conservative: borrowing a direct place can permanently keep a moved-from local qualified. Direct overwrites by unqualified rvalues do not clear the local, preserving compatibility with earlier aggregate behavior but reducing precision. Shared borrow mutation depends on `is_freeze`, and any semantic changes to Freeze or raw pointer permissions can affect analysis precision. The `fmt_diff_with` borrow branch appears to format `self.qualif` against `old.borrow`, which is suspicious for debugging output even if not semantic.

## Test/Build Signals
Useful signals are dataflow dump tests, const promotion tests with moves and `Drop`, borrow escape tests, raw pointer/address-of const checks, and MIR bodies with calls returning qualifying types. Failures typically present as changed promotion acceptance, missing `StorageDead` clearing, or dataflow debug differences.
