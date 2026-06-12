# Research: sources/rust/library/coretests/tests/num/flt2dec/mod.rs

## Purpose
This file is the shared float-to-decimal test harness for `core::num::imp::flt2dec`. It provides reusable sanity, exact-format, shortest-format, and formatted-string checks used by the Dragon, Grisu, estimator, and random-equivalence submodules.

## Important APIs and Data Structures
The imports cover `DecodableFloat`, `Decoded`, `FullDecoded`, `Sign`, `decode`, `round_up`, and public formatter entry points such as `to_shortest_str`, `to_shortest_exp_str`, `to_exact_exp_str`, and `to_exact_fixed_str`. `Formatted` and `Part` are used to assemble generated formatting pieces into strings.

`decode_finite` unwraps only finite decoded floats. `check_shortest!`, `try_exact!`, `try_fixed!`, `check_exact!`, and `check_exact_one!` implement assertion scaffolding around digit buffers and decimal exponents. The local `TestableFloat` trait abstracts `f16`, `f32`, and `f64` construction through `ldexpi`.

## Control Flow
The harness defines expected shortest and exact decimal cases for `f16`, `f32`, and `f64`, including normal values, subnormals, maxima, powers of two, tie cases, and Paxson stress inputs. Exact tests also exercise rounding to significant-digit and fixed-width requests.

The string-format tests call a supplied digit-generation function through `to_string_with_parts`, then compare complete strings for sign policy, zero and negative zero, infinities, NaN, fixed decimal output, exponential output, uppercase/lowercase exponent markers, short-vs-scientific thresholds, huge precision requests, and target-gated `f16` extremes.

## Dependencies
This file depends on `core::num::imp::flt2dec`, `core::num::imp::fmt`, `MaybeUninit` buffers, UTF-8 conversion for generated digits, and `crate::num::{ldexp_f32, ldexp_f64}`. Some `f16` coverage depends on `target_has_reliable_f16`.

## Integration Points
`strategy/dragon.rs` and `strategy/grisu.rs` call the exported helper functions with their respective `format_shortest` and `format_exact` implementations. `random.rs` provides broader equivalence testing against those same strategy APIs. This module is the central contract for converting decoded finite floats into decimal digit/exponent pairs and final formatted strings.

## Risks
Many expected values are exact decimal strings for difficult binary floating-point inputs, so maintenance mistakes can be subtle. Very large output tests are intentionally skipped under Miri because they are too slow. Some exact `f64` tests are skipped on MSVC in strategy callers due to historical runtime `exp2` behavior.

## Test/Build Signals
Passing strategy tests that reuse this harness signal that digit generation, rounding, exponent selection, sign handling, and final string assembly agree with the hard-coded regression and stress corpus.
