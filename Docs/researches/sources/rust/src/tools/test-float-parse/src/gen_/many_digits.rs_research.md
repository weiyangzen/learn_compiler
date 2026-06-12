# Research: sources/rust/src/tools/test-float-parse/src/gen_/many_digits.rs

## Purpose

This module generates millions of deterministic random decimal strings with 100 to 400 digits, optional decimal points, and optional exponents. It stresses parser performance and correctness on large textual inputs.

## Important APIs and Data Structures

Important APIs are `RandDigits<F>`, `ITERATIONS`, `POSSIBLE_NUM_DIGITS`, `EXP_RANGE`, `ChaCha8Rng`, `Uniform<u32>`, and the fixed `SEED`. The write context is a generated `String`.

## Control Flow

`new` seeds the RNG and prepares a uniform digit distribution. Each `next` chooses length, decimal presence, exponent presence, optional decimal position, fills the string with random digits, and appends an exponent when selected.

## Dependencies

Dependencies are `rand`, `rand_chacha`, standard formatting, and the shared `Float`/`Generator` traits. The generator is deterministic because it uses a fixed seed.

## Integration Points

It integrates as the `random digits` generator in `register_float` and is considered huge by the runner because its total test count is five million per float type.

## Risks

Risks include runtime cost, allocation cost from owned strings, and parser-rational cache limits if exponent ranges expand beyond cached powers of ten. Because it is random-looking but deterministic, changing the seed changes regression reproducibility.

## Test and Build Signals

Signals include progress totals, `--skip-huge` filtering, selected `rand digits` runs, and validation failures on generated long inputs.
