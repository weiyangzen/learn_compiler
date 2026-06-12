# Research: sources/rust/compiler/rustc_mir_transform/src/cost_checker.rs

## Purpose
This file estimates MIR inlining cost for callee bodies or blocks. It assigns penalties and bonuses based on operations that affect code size, call count, unwind paths, and optimizable constant branches.

## Important APIs/data structures
`CostChecker` is a MIR `Visitor` carrying `TyCtxt`, `TypingEnv`, optional `Instance`, callee body, accumulated penalty, and bonus. Constants such as `INSTR_COST`, `CALL_PENALTY`, `LANDINGPAD_PENALTY`, and `CONST_SWITCH_BONUS` define the scoring model. `is_call_like` classifies terminators for function-level cost adjustments.

## Control flow
Clients construct a checker with `new`, optionally call `add_function_level_costs`, then visit MIR and read `cost()`. Statement visits charge assignments and non-diverging intrinsics. Operand visits can add bonuses for UB runtime checks that will not be preserved. Terminator visits charge calls, tail calls, drops that actually need drop, asserts, inline asm, unwinding landing pads, resumes, and large switches; they add bonuses for constant switches and unreachable terminators. Runtime-only assumptions are enforced with bugs on analysis-only terminators such as `Yield` or false edges.

## Dependencies
It depends on MIR visitor APIs, type instantiation through `Instance::instantiate_mir`, type `needs_drop`, session options for MIR inline debug preservation and checks, and MIR terminator/statement classifications.

## Integration points
The inliner uses this cost model to decide whether a callee is cheap enough to inline. `is_call_like` is also useful for distinguishing single-call wrapper functions, which receive an extra bonus because inlining them does not increase total calls.

## Risks
The model is heuristic and can over- or under-inline if costs drift from backend realities. Optional runtime checks and overflow checks depend on session options, so preserving debug MIR can change cost. Type instantiation must be applied before `needs_drop`; otherwise generic callees may be mispriced.

## Test/build signals
Signals include inlining tests for small wrappers, intrinsic-heavy code, drops with and without drop glue, landing pads, large switches, constant switches, overflow assertions, UB-check operands, and runtime MIR validation ensuring forbidden terminators are absent before costing.
