# Research: sources/rust/src/tools/compiletest/src/directives/needs.rs

## Purpose

`needs.rs` evaluates `needs-*` directives that require target, toolchain, runtime, sanitizer, linker, assembly, or filesystem capabilities before a test can run.

## Important APIs and Data Structures

- `handle_needs()` returns `IgnoreDecision` for a single `DirectiveLine`.
- `Need` pairs a directive name, boolean condition, and ignore reason.
- `CachedNeedsConditions` stores expensive or reusable capability checks, including sanitizer support, xray, rust-lld, dlltool, symlink availability, LLVM zstd, and common assembly mnemonics.
- Helper probes include `find_dlltool()`, `has_symlinks()`, `llvm_has_zstd()`, and `has_mnemonic()`.

## Control Flow

`CachedNeedsConditions::load()` runs once per config and records capability booleans. For each directive, `handle_needs()` first handles structured value directives such as `needs-target-has-atomic`, `needs-crate-type`, and `needs-asm-mnemonic`. It ignores `needs-llvm-components` and `needs-backends` because those are handled in `directives.rs`. Other `needs-*` names are matched against the `Need` table: true continues, false ignores, unknown errors.

## Dependencies

The module depends on `common::Config`, target cfg data, sanitizer enums, known atomic widths and crate types, `query_rustc_output()`, `build_helper::targets`, filesystem/environment APIs, and `DirectiveLine`.

## Integration Points

`DirectivesCache::load()` constructs `CachedNeedsConditions`. `make_test_description()` calls `handle_needs()` during test collection to set ignored status before the executor sees tests.

## Risks

Several probes execute the compiler or inspect host filesystem state, so caching is important. Some checks are host-biased, notably symlink availability. LLVM zstd and mnemonic queries assume usable unstable `--print` outputs and panic on unexpected text. Structured directives validate known values and poison the test on unknown widths or crate types.

## Test and Build Signals

`directives/tests.rs` covers sanitizer needs, profiler runtime, asm support, threads, target atomics, supported crate types, target std, rust-lld-adjacent conditions indirectly, and asm mnemonic queries. Cross-target bootstrap test collection is the main integration signal.
