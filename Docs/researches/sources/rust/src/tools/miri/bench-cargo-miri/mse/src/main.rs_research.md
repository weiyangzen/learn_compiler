# Research: sources/rust/src/tools/miri/bench-cargo-miri/mse/src/main.rs

## Purpose

This benchmark computes mean squared error between static PCM samples and a byte-encoded reference buffer, creating a deterministic numeric workload for Miri.

## Important APIs and Data Structures

Important items are static slices `EXPECTED: &[u8]` and `PCM: &[i16]`, `read_i16`, and `mse`. `read_i16` copies two bytes into a fixed array and converts them with `i16::from_ne_bytes`; `mse` accumulates squared differences into an `f64`.

## Control Flow

`main` runs `mse(PCM.len(), PCM, EXPECTED)` twice. `mse` computes `max_samples`, loops over sample indexes, decodes the reference value, reads the PCM value, computes absolute difference, squares it, accumulates as `f64`, and divides by sample count.

## Dependencies

It depends only on standard library slice indexing, array copying, integer arithmetic, and floating-point conversion. The source contains large static literals but no external data files.

## Integration Points

The benchmark integrates with Miri's array/slice indexing, bounds checks, integer overflow semantics for debug builds, and floating-point execution paths.

## Risks

Because `read_i16` uses native-endian conversion, the exact decoded values are target-endian dependent. The code does not assert the final MSE, so it is primarily a performance workload, not a correctness oracle.

## Test and Build Signals

Signals are successful `cargo run --locked` and completion under `./miri bench`. Cross-target runs should account for the native-endian interpretation.
