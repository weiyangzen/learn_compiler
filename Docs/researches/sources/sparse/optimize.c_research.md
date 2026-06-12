# Research: sources/sparse/optimize.c

## Purpose
`optimize.c` coordinates Sparse's IR optimization pipeline for a single `struct entrypoint`. It runs CFG cleanup, SSA conversion, instruction simplification, common subexpression elimination, memory simplification, liveness analysis, and optional deathnote generation.

## Important APIs/Data Structures
- Global `int repeat_phase` is the pass-coordination bitmask used by simplifiers to request repeated work or CFG cleanup.
- Public `optimize(struct entrypoint *ep)` is the pipeline entry point.
- Internal helpers:
  - `clear_symbol_pseudos()` clears symbol-to-pseudo backpointers on entrypoint accesses.
  - `clean_up_insns()` applies `simplify_instruction()` and feeds surviving instructions to CSE.
  - `cleanup_cfg()` kills unreachable blocks and rebuilds dominators.

## Control Flow
`optimize()` optionally dumps initial IR, performs early unreachable-block and CFG simplification, builds dominators, optionally converts memory to SSA, and returns early if `PASS_OPTIM` is disabled. The main loop repeatedly simplifies memory operations, simplifies instructions, eliminates CSE, packs blocks, and refreshes CFG/dominator state when requested. After a stable point it verifies flow, clears symbol pseudos, computes liveness, runs flow simplification, and jumps back to repeat if flow changes. When `dbg_dead` is set it appends pseudo death tracking.

## Dependencies
Includes `flowgraph.h`, `linearize.h`, `liveness.h`, `simplify.h`, `flow.h`, `cse.h`, `ir.h`, and `ssa.h`. It also consumes pass/debug globals such as `fdump_ir`, `fpasses`, and `dbg_dead`, which are declared through included headers from this subset's option machinery.

## Integration Points
- Called after linearization to transform a function entrypoint before later consumers inspect final IR.
- Uses opcode and instruction invariants produced by the parser/linearizer path.
- Cooperates with simplification passes through `repeat_phase`.
- Emits debug dumps with `show_entry()` for configured pass points.

## Risks
- Incorrect `repeat_phase` handling can produce missed optimization opportunities or infinite repeats.
- The loop assumes `simplify_instruction()` preserves `insn->bb` consistency or clears it for deleted instructions.
- Clearing symbol pseudos before liveness is necessary; missed cleanup can retain stale pseudo references.
- The `goto repeat` after flow simplification makes pass ordering sensitive to side effects in liveness and CFG cleanup.

## Test/Build Signals
- `ir_validate()` and `vrfy_flow()` are built-in runtime validation signals.
- Tests should compare IR dumps with `PASS_LINEARIZE`, `PASS_MEM2REG`, and `PASS_OPTIM` enabled/disabled.
- Optimization bugs often surface as assertion failures in `clean_up_insns()` or invalid CFG/liveness after `simplify_flow()`.
