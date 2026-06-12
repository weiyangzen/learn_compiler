# Research: sources/rust/src/tools/miri/tests/genmc/pass/litmus/MPU2_rels_acqf.rs

## Purpose

Translated from GenMC's "litmus/MPU2+rels+acqf" test. It exercises Miri-GenMC exploration of weak-memory executions for this litmus pattern and records the outcomes that should remain allowed for a passing run.

## Important APIs/Data Structures

- Shared/static state: `X`: `AtomicU64`; `Y`: `AtomicU64`.
- Important local functions: `miri_start`.
- Atomic operations used: `load`, `store`, `compare_exchange`; orderings present: `Relaxed`, `Acquire`, `Release`.

## Control Flow

- Entry is `miri_start`, exported with `#[unsafe(no_mangle)]` for the Miri harness rather than using normal Rust `main`.
- It creates 4 pthread closure site(s), joins them with the GenMC utilities when required, then inspects final shared state.
- Local functions visible in this file: `miri_start`.

## Dependencies

- Depends on the local Miri GenMC test utility module for pthread spawning, joining, stderr helpers, and assumptions.
- Depends on the local Miri test utility module for helper shims such as `miri_genmc_assume`.
- Rust imports include `use std::fmt::Write`, `use std::sync::atomic::AtomicU64`, `use std::sync::atomic::Ordering::*`, `use crate::genmc::*`, `use crate::utils::*`.

## Integration Points

- Integrated into the Miri GenMC compiletest suite; revisions and stderr normalization compare explored executions and verification summaries.
- The file is intentionally small and self-contained so the model checker can enumerate all relevant interleavings.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Memory-order changes can silently alter the set of allowed executions, so any edit must be checked against the intended litmus outcome.
- CAS loops and failed compare-exchange paths can greatly expand GenMC state space or change release-sequence behavior.

## Test/Build Signals

- Adjacent expected stderr file exists at `sources/rust/src/tools/miri/tests/genmc/pass/litmus/MPU2_rels_acqf.stderr`.
- Revision/output baselines include `sources/rust/src/tools/miri/tests/genmc/pass/litmus/MPU2_rels_acqf.stderr`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
