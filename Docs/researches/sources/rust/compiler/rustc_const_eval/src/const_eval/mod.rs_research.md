# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/mod.rs

## Purpose
This module file wires together const-eval submodules, re-exports the public CTFE surface used elsewhere in rustc, defines the valtree size limit, and provides small query helpers for destructuring constants and computing enum variant tags.

## Important APIs/Data Structures
- Submodules: `dummy_machine`, `dyn_trait`, `error`, `eval_queries`, `fn_queries`, `machine`, `type_info`, and `valtrees`.
- Re-exports expose dummy machine, error, eval query, fn query, and machine APIs.
- `VALTREE_MAX_NODES` caps type-level constant valtrees at 100,000 nodes.
- `try_destructure_mir_constant_for_user_output` converts a MIR `ConstValue` into `DestructuredConstant` fields for diagnostics/user output.
- `tag_for_variant_provider` computes an enum variant tag using layout through `DummyMachine`.

## Control Flow
Constant destructuring builds a monomorphic read-only eval context, handles arrays, nonempty ADTs, and tuples, projects each field, converts projected operands back to `ConstValue` in diagnostic mode, and returns arena-allocated field data plus optional variant. Tag computation creates an interpreter with `DummyMachine`, computes the layout, and asks the interpreter for the variant tag.

## Dependencies
The file depends on MIR constant types, type layouts, `InterpCx`, `DummyMachine`, `mk_eval_cx_for_const_val`, and `op_to_const`.

## Integration Points
Other rustc components use these re-exports and providers for diagnostics, pattern output, query registration, and type-level constant handling. `VALTREE_MAX_NODES` is consumed by `valtrees.rs`.

## Risks
`try_destructure_mir_constant_for_user_output` is best-effort and discards projection/conversion errors, so diagnostics may omit detail rather than fail hard. The helper assumes only arrays, ADTs, and tuples are destructurable. `tag_for_variant_provider` unwraps layout/tag operations, relying on caller/query invariants.

## Test/Build Signals
Signals include diagnostic formatting for aggregate constants, enum variant tag layout tests, valtree overflow tests, and compile errors if submodule APIs or re-export expectations change.
