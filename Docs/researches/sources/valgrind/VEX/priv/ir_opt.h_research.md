# Research: sources/valgrind/VEX/priv/ir_opt.h

## Purpose

`ir_opt.h` declares the internal VEX optimizer interface for `IRSB` blocks. It exposes the top-level optimizer, individual cleanup/tree-building passes, and small IR block manipulation helpers used by nearby translation and code-generation stages.

The header is the contract between optimizer implementation and the rest of VEX. It makes explicit that `do_iropt_BB` is controlled by global `vex_control` plus a per-call register-update policy, and that several lower-level passes mutate their input blocks destructively.

## Important APIs/Data Structures

- `do_iropt_BB(...)` returns an optimized `IRSB*`. It accepts the block, a clean-helper specialization callback, a precise-memory-exception callback, a `VexRegisterUpdates` policy, the guest start address, and guest architecture.
- `cprop_BB(IRSB*)` performs constant propagation and folding and returns a block.
- `do_deadcode_BB(IRSB*)` removes dead temporary definitions and destructively modifies the block.
- `ado_treebuild_BB(...)` builds larger safe expression trees in-place before instruction selection and returns the highest guest-addressed byte observed in the block, or `Addr_MAX` when unknown.
- `do_minimal_initial_iropt_BB(IRSB*)` performs the initial flattening and minimal cleanup that later optimization assumes has happened.
- `concatenate_irsbs(IRSB* dst, IRSB* src)` appends one block to another while renumbering source temps and replacing the destination block ending.
- `deltaIRStmt(IRStmt* st, Int delta)` destructively offsets temp numbers inside a statement.

The header itself defines no new structs or enums; it relies on `IRSB`, `IRExpr`, `IRStmt`, `VexRegisterUpdates`, `Addr`, `VexArch`, and scalar VEX types from included public headers.

## Control Flow

Callers normally use this header in two phases. First they pass freshly translated IR through `do_minimal_initial_iropt_BB`, which establishes flattened IR and minimal simplification. Later they pass that block to `do_iropt_BB`, which applies level-dependent optimization under `vex_control`.

For instruction-selection preparation, callers can invoke `ado_treebuild_BB` after optimization. This pass is documented as destructive and returns a guest-address signal used by later stages. Utility callers that splice or clone IR can use `concatenate_irsbs` and `deltaIRStmt`, but those helpers mutate IR and assume the caller has already decided the block composition is semantically valid.

## Dependencies

`ir_opt.h` includes `libvex_basictypes.h`, `libvex_ir.h`, and `libvex.h`. Those headers supply scalar types, IR node declarations, architecture enums, `VexRegisterUpdates`, and the `VexControl`-driven optimizer context described in comments.

The declarations are implemented in `ir_opt.c`. The function pointer types tie this header to frontend helper-specialization logic and precise-memory-exception policy supplied by translation/control code.

## Integration Points

- Translation frontends integrate through `do_minimal_initial_iropt_BB`, `do_iropt_BB`, `specHelper`, and `preciseMemExnsFn`.
- Main VEX control integrates through global `vex_control`, especially optimization level, expression folding, unroll threshold, verbosity, and register-update behavior.
- Instruction selection integrates through `ado_treebuild_BB`, which restructures flat temp bindings into larger trees that selectors can match more effectively.
- IR composition utilities integrate through `concatenate_irsbs` and `deltaIRStmt`, which are useful when duplicating, unrolling, or joining blocks.

## Risks

- The API mixes returning new blocks with destructive mutation. `cprop_BB` and `do_iropt_BB` return `IRSB*`, while `do_deadcode_BB`, `ado_treebuild_BB`, and `deltaIRStmt` mutate inputs; callers must not assume ownership or immutability patterns are uniform.
- `do_iropt_BB` relies on external callbacks for correctness around helper replacement and precise exception flushing. A callback that under-reports effects can make optimizer transformations unsafe.
- `ado_treebuild_BB` changes statement ordering and expression shape, so callers must only use it after optimization phases that tolerate its output shape or immediately before consumers expecting tree-built IR.
- `concatenate_irsbs` is documented as not checking whether concatenation is meaningful or valid. It only performs mechanical temp renumbering and block-end replacement.

## Test/Build Signals

Build signals are declaration/definition consistency with `ir_opt.c` and compile coverage for every caller using these prototypes. Signature changes should force updates in translation, optimization, and instruction-selection call sites.

Test signals should validate the intended call sequence: translated block through `do_minimal_initial_iropt_BB`, then `do_iropt_BB`, then optionally `ado_treebuild_BB`. Tests should also cover callback behavior, all supported `VexRegisterUpdates` modes, destructive mutation expectations, and temp renumbering correctness after `deltaIRStmt` or `concatenate_irsbs`.
