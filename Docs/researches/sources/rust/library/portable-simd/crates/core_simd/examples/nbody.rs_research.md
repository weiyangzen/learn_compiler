# Research: sources/rust/library/portable-simd/crates/core_simd/examples/nbody.rs

## Purpose
This example ports a benchmark-game n-body simulation to portable SIMD, demonstrating vectorized position and velocity math for a small solar-system model.

## Important APIs/Data Structures
The `Body` struct stores position `x: f64x4`, velocity `v: f64x4`, and scalar `mass`. Constants define solar mass, days per year, five bodies, and initial state. Internal functions include `offset_momentum`, `energy`, `advance`, and public `run`.

## Control Flow
`run` copies the static body array, offsets solar momentum, records initial energy, advances the simulation `n` steps, and records final energy. `advance` computes pairwise position differences, calculates magnitudes in pairs using `f64x2`, applies velocity updates to each pair of bodies, then updates positions. `energy` computes kinetic and potential energy through reductions.

## Dependencies
It depends on nightly `portable_simd`, `core_simd::simd::prelude::*`, `std_float::StdFloat` for floating-point methods, and standard `f64::consts::PI`.

## Integration Points
The example exercises `f64x4`, `f64x2`, vector reductions, lane indexing, vector/scalar splats, arithmetic assignment operators, and square roots from the floating extension crate.

## Risks
The implementation assumes `N_BODIES = 5`; the pairwise magnitude loop steps by two and would need care if the pair count changed. It is optimized for demonstration, not general-purpose n-body simulation. Floating-point precision and platform math differences can affect exact energy values.

## Test/Build Signals
`cargo test --example nbody` runs 1000 iterations and checks the initial and final energies approximately against fixed expected values.
