# Research: sources/rust/library/compiler-builtins/builtins-test/tests/lse.rs

## Purpose
This AArch64-only test validates outlined atomic runtime symbols with both LL/SC fallback and optional LSE execution paths.

## Important APIs/Data Structures
Helpers include `with_maybe_lse_atomics`, `run_fuzz_tests_with_lse_variants`, `int_ty!`, and macro-generated tests for CAS, swap, fetch-add, fetch-clear, fetch-xor, and fetch-or symbols. It uses `get_have_lse_atomics` and `set_have_lse_atomics` from `aarch64_outline_atomics`.

## Control Flow
Each test locks a global mutex, saves the current LSE flag, sets the desired flag, runs deterministic `fuzz_2`, and restores the flag. CAS tests verify failed and successful compare-and-swap return/store behavior. Swap and fetch-op tests verify old-value returns and new target contents.

## Dependencies
It depends on `std::sync::Mutex`, AArch64 feature detection, `compiler_builtins::aarch64_outline_atomics`, `compiler_builtins::{foreach_*}` macro families, and `builtins_test::fuzz_2`.

## Integration Points
This is the direct test companion to `compiler-builtins/src/aarch64_outline_atomics.rs`. It validates exported compiler-rt-compatible names such as `__aarch64_cas8_acq_rel`.

## Risks
The test mutates global CPU-feature state, so the mutex is required to prevent parallel test interference. Enabling LSE without real hardware support would be unsound, guarded by `is_aarch64_feature_detected!("lse")`.

## Test/Build Signals
Only built on `target_arch = "aarch64"`. CI target coverage must include AArch64 to exercise these symbols; hardware LSE path runs only when the CPU advertises the feature.
