# Research: sources/rust/src/tools/miri/ci/ci.sh

## Purpose
This is the main Miri CI orchestration script. It validates the host target, installs/builds Miri, then runs test matrices across host and selected foreign targets.

## Important APIs/Data Structures
Important helpers are `begingroup`, `endgroup`, `run_tests`, and `run_tests_minimal`. Important environment knobs include `HOST_TARGET`, `TEST_TARGET`, `GC_STRESS`, `MIR_OPT`, `MANY_SEEDS`, `TEST_BENCH`, `CARGO_MIRI_ENV`, `FEATURES`, `MIRIFLAGS`, and `CARGO_EXTRA_FLAGS`.

## Control Flow
The script checks `rustc -vV` host, sets strict build flags, installs release Miri, builds debug Miri with `expensive-consistency-checks,genmc`, then selects a case by `HOST_TARGET`. Each case runs UI tests, optional GC stress, MIR-opt tests, many-seeds tests, benchmarks, cargo-miri integration tests, and cross-target/minimal target smoke tests.

## Dependencies
It depends on bash, rustc/cargo, the local `./miri` script, Python, optional `hyperfine`, cargo-miri, target toolchains/sysroots, and CI grouping syntax.

## Integration Points
This script ties together the main Miri crate, cargo-miri, benchmarks under `bench-cargo-miri`, target JSON tests, and test-cargo-miri suites.

## Risks
The target matrix is host-specific and must be updated as platform support changes. The environment-confusion branch intentionally mutates `RUSTC`, `MIRI`, and `.cargo/config.toml`, so cleanup is important.

## Test/Build Signals
The top-level signal is zero exit status. Fine-grained signals are successful `./miri install`, `./miri build`, `./miri test`, benchmark smoke runs, and `test-cargo-miri/run-test.py`.
