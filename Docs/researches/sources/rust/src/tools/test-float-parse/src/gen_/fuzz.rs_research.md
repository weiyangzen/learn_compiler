# Research: sources/rust/src/tools/test-float-parse/src/gen_/fuzz.rs

## Purpose

This module implements deterministic random bit-pattern testing for each float type. It complements exhaustive and structured generators by sampling broad binary representations.

## Important APIs and Data Structures

Important APIs are `Fuzz<F>`, the global `FUZZ_COUNTS: Mutex<BTreeMap<TypeId, u64>>`, `Fuzz::set_iterations`, `ChaCha8Rng`, `SEED`, and `StandardUniform` for generating `F::Int` values.

## Control Flow

Before registration completes, `set_iterations` stores the iteration count for a float type. `new` seeds a ChaCha RNG, iterates from zero to the selected count, generates random integer bit patterns, converts them with `F::from_bits`, and writes exponential text for validation.

## Dependencies

Dependencies are `rand`, `rand_chacha`, the crate's float traits, a deterministic seed from the crate root, and synchronized global state for per-type counts.

## Integration Points

It integrates with CLI `--fuzz-count`, default count selection in `register_float`, and the parallel test runner. For types that also have exhaustive coverage, the default fuzz count is reduced to catch high-bit failures earlier without duplicating all exhaustive work.

## Risks

Risks include hidden global-state ordering requirements: `Fuzz::total_tests` panics if `set_iterations` was not called for the type. Very large counts can also dominate runtime unless filtered or skipped.

## Test and Build Signals

Signals include `--list` totals, selected fuzz runs, and stable reproduction because the RNG seed is fixed. A failed validation message includes the generated input string and parsed float result.
