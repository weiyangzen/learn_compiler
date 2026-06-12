# Research: sources/valgrind/cachegrind/cg_branchpred.c

## Purpose
`cg_branchpred.c` implements Cachegrind's branch predictor simulation for conditional and indirect branches. It is included directly by `cg_main.c`.

## Important APIs/Data Structures
- `N_IADDR_LO_ZERO_BITS` encodes architecture-specific instruction-address alignment.
- Conditional prediction uses a 16K table of 2-bit saturating counters indexed by global history and instruction address bits.
- `shift_register` stores recent conditional branch history.
- Indirect prediction uses `btac[N_BTAC]`, a 512-entry branch target address cache.
- `do_cond_branch_predict()` and `do_ind_branch_predict()` return `1` for misprediction and `0` for correct prediction.

## Control Flow
For conditional branches, the simulator builds an index from low address bits and history, predicts taken when the selected counter is at least 2, compares with the actual branch result, updates global history, and saturates the counter up or down. For indirect branches, it predicts the previously seen target for the indexed branch address, compares it with the actual target, then stores the new target.

## Dependencies
It depends on Valgrind basic types, `tl_assert`, `Addr`, and architecture macros. It is not a separate compilation unit; it relies on the including Cachegrind context for headers and symbols.

## Integration Points
`cg_main.c` calls these helpers from `log_cond_branch()` and `log_ind_branch()` when `--branch-sim=yes` is active. Their counters contribute to `Bc/Bcm` and `Bi/Bim` output events.

## Risks
- The predictor is deliberately simple and not a faithful model of modern CPUs.
- Address alignment constants must match guest architecture instruction alignment.
- Global arrays are process-wide and not reset per thread or phase unless the process restarts.
- Return-address prediction is intentionally not modeled.

## Test/Build Signals
Signals are successful builds for every supported `VGA_*` architecture and stable branch event totals in Cachegrind output. Microbenchmarks with predictable, alternating, and indirect branch patterns can verify counter behavior.
