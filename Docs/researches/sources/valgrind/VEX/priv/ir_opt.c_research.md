# Research: sources/valgrind/VEX/priv/ir_opt.c

## Purpose

`ir_opt.c` implements VEX's IR optimizer and the pre-instruction-selection tree builder for `IRSB` basic blocks. Its contract is semantic preservation of guest state, guest memory, and exits while allowing guest registers to be materialized only at the observation points required by the selected `VexRegisterUpdates` mode.

The file handles the full local optimization pipeline: flattening into atomic SSA-like form, redundant guest-state GET/PUT elimination, constant propagation and folding, dead temporary removal, clean-helper specialization, common subexpression elimination, indexed guest-state `GetI`/`PutI` forwarding and removal, simple loop unrolling, and late tree building. It is intentionally conservative around memory ordering, dirty helpers, guest-state aliasing, and precise memory-exception requirements.

## Important APIs/Data Structures

- `do_iropt_BB` is the main exported optimizer entry point. It consumes a flat `IRSB`, frontend helper-specialization callback, precise-memory-exception callback, register-update policy, guest address, and guest architecture.
- `do_minimal_initial_iropt_BB` performs the required early flattening and minimal copy/constant propagation before the main optimizer assumes flat IR.
- `cprop_BB`, `do_deadcode_BB`, `ado_treebuild_BB`, `concatenate_irsbs`, and `deltaIRStmt` are externally visible utility passes declared in `ir_opt.h`.
- `HashHW` is a small growable linear map over `HWord` keys and values. It is used as a map or set for guest-state ranges, temp substitution, available expressions, and CSE temp aliases.
- Guest-state range keys are encoded as `(min_offset << 16) | max_offset` by `mk_key_GetPut` and `mk_key_GetIPutI`; `invalidateOverlaps` invalidates partially overlapping ranges.
- `TmpOrConst` and `AvailExpr` describe CSE-able expression shapes, including unary/binary operations, `F64i` constants, `ITE`, `GetI`, clean helper calls, and optional loads.
- `GSAliasing` models `ExactAlias`, `NoAlias`, and `UnknownAlias` for non-indexed and indexed guest-state accesses.
- `Interval` and `ATmpInfo` drive tree building. `ATmpInfo` stores a one-shot temp binding, whether the expression loads memory, and the guest-state interval read by the expression.

## Control Flow

The optimizer expects IR blocks to be flattened first. `flatten_BB` rewrites complex expressions into `WrTmp` assignments, leaving statements with atomic operands. `do_minimal_initial_iropt_BB` calls this flattener, removes redundant GETs, runs copy/constant propagation without folding, and strips a redundant final IP `Put` when it exactly matches the block's `next`.

`do_iropt_BB` then runs according to `vex_control.iropt_level`. Level 0 returns the flat block. Level 1 runs `cheap_transformations`: redundant GET removal, redundant PUT removal when the update policy allows it, constant propagation and folding, dead-code elimination, helper specialization, and dead-code elimination again. ARM guests receive an extra cleanup sequence because Thumb2 translation is known to produce additional temporary code.

At optimization level above 1, `considerExpensives` scans the flat block for `GetI`/`PutI` and floating/vector temporaries. Floating or vector temporaries can trigger CSE. `GetI`/`PutI` triggers `expensive_transformations`, which runs CSE, Add32/Sub32 chain collapsing, redundant `GetI` forwarding from earlier `PutI`, redundant `PutI` removal, and dead-code elimination, followed by another cheap cleanup. If a simple self-loop or terminal conditional self-loop is detected, `maybe_loop_unroll_BB` deep-copies the block two, four, or eight times according to `iropt_unroll_thresh`, renumbers temps with `deltaIRStmt`, re-flattens, and runs cleanup again.

`cprop_BB_WRK` scans forward with a temp-to-expression environment. It substitutes previous temp/constant bindings, folds expressions when enabled, suppresses trivial tmp-to-tmp and non-`F64i` constant bindings, folds false guarded stores/loads/exits into no-ops or simpler assignments, and later repairs always-true `LoadG` statements into unconditional load plus conversion pairs.

`do_deadcode_BB` scans backward from `bb->next`, tracks live temps, deletes unused `WrTmp` bindings and false guarded dirty calls, and truncates a block after the earliest unconditional side exit by moving that exit's target into `bb->next`.

`ado_treebuild_BB` is a late scheduling/tree-building pass. It first counts temp uses and records the maximum guest address from `IMark` statements. Then it scans forward, holding single-use temp definitions in a small one-shot environment so later statements can absorb them into expression trees. It emits held expressions before any statement that would invalidate them through memory stores, guest-state writes, precise-exception requirements, memory bus events, or ABI hints.

## Dependencies

This file includes `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `main_util.h`, `main_globals.h`, and `ir_opt.h`. It depends heavily on VEX IR constructors, deep/shallow copy helpers, type queries, atom/flatness predicates, pretty-printers, assertions, allocation through `LibVEX_Alloc_inline`, and global control state through `vex_control`.

The optimizer delegates target-specific policy through callbacks instead of directly knowing frontend details. `specHelper` may replace clean helper calls with better IR expressions, and `preciseMemExnsFn` decides whether guest-state ranges must be flushed before memory exception points for the active `VexRegisterUpdates` mode.

## Integration Points

- Frontends feed translated blocks through `do_minimal_initial_iropt_BB` and then `do_iropt_BB`; the comment in `do_iropt_BB` states that the main optimizer expects this earlier flattening.
- Guest architecture affects behavior through `guest_arch`; PPC64 is forcibly flattened as a workaround, and ARM receives extra cleanup.
- Runtime/debug behavior is controlled by `vex_control.iropt_level`, `iropt_fold_expr`, `iropt_verbosity`, `iropt_unroll_thresh`, and register-update mode.
- The tree builder returns the highest guest address seen in `IMark` statements, integrating with later code generation decisions such as event-check elision.
- `concatenate_irsbs` supports clients that splice blocks by extending the destination type environment, renumbering source temps, appending copied statements, and replacing the destination block ending.

## Risks

- Most passes assume flat IR and assert aggressively when unexpected nested forms appear. Any producer that bypasses `do_minimal_initial_iropt_BB` can trip invariants or allow an unsafe transformation.
- Guest-state alias analysis is intentionally conservative and limited. It can miss optimization opportunities, and mistakes in range/bias normalization would be correctness-critical for `GetI`/`PutI` transformations.
- Precise exception handling is subtle. The file's own implementation notes call out redundant `PutI` removal as historically questionable around precise exceptions.
- Dirty helpers are hard boundaries unless their effects are precisely described. Missing or inaccurate `fxState`, memory-effect flags, or guest-state pointer usage can make optimization reorder too much or flush too little.
- `HashHW` is linear and allocation-only. This is simple but can become expensive in large blocks or expression-rich optimization levels.
- CSE of loads is normally disabled because it can be unsafe for racy or spin-loop style guest code; it is only enabled in disabled MSVC-specific hack code.
- `collapse_AddSub_chains_BB` contains a local `IRPutI *puti = st->Ist.PutI.details;` before checking `st->tag == Ist_PutI`, which relies on the union access not being used unless the subsequent condition passes. It is a maintenance hazard even if tolerated by the current C implementation.
- `concatenate_irsbs` mutates `src->next` via `deltaIRExpr(src->next, delta)` while deep-copying statements. Callers must not assume the source block remains untouched.

## Test/Build Signals

Compilation should catch mismatches with `ir_opt.h`, missing IR tags in switch statements, and type signature drift for exported functions. Assertion-heavy debug builds are important because many transformations rely on flatness, atom-ness, temp definition-before-use, type equality, and valid guest-state offsets.

Behavioral validation should compare optimized and unoptimized execution for blocks containing side exits, dirty helpers, memory loads/stores, guarded loads/stores, CAS/LLSC, `GetI`/`PutI`, vector/floating temporaries, and simple loops. Tests should vary `iropt_level`, `iropt_fold_expr`, `iropt_unroll_thresh`, and each meaningful `VexRegisterUpdates` mode. Useful focused signals include no dead temp uses after `do_deadcode_BB`, no non-flat output after flatten-dependent passes, preserved memory operation ordering, correct guest-state materialization at memory exception points, and identical final `next`, `jumpkind`, and guest-visible state.
