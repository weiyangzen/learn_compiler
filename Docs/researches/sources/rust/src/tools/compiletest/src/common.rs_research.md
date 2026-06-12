# Research: sources/rust/src/tools/compiletest/src/common.rs

## Purpose
Defines the shared compiletest configuration model, test mode enums, pass/fail/run classifications, target cfg discovery, and helper state consumed by the compiletest runner. It is the central schema for one compiletest invocation. The source currently has 1350 lines and 51046 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Important types include `TestMode`, `TestSuite`, `PassFailMode`, `ForcePassMode`, `RunResult`, `CompareMode`, `Debugger`, `PanicStrategy`, `Sanitizer`, `CodegenBackend`, the large `Config` struct, and target capability types such as `TargetCfgs`/`TargetCfg`. Methods classify modes, choose output/aux directory disambiguators, convert backend names, expose pass/check/run predicates, and derive cfg information from rustc output.

## Control Flow
Startup code parses CLI/environment data into `Config`, then later runner modules use this file to decide how tests are compiled, compared, ignored, run, and filtered. Target cfg construction shells out to the compiler under test, parses cfg lines and supported crate types, and caches/normalizes information for directive evaluation.

## Dependencies
Depends on `build_helper::git`, `camino` UTF-8 paths, `semver`, local `edition`, `fatal`, and `util` helpers. It also bridges panic strategy values to `miropt_test_tools` and uses `serde` for deserializable config fragments.

## Integration Points
Integrated by `compiletest::cli`, config parsing, directive handling, test discovery, and every runner path that needs target, host, debugger, sanitizer, edition, or output-layout decisions.

## Risks
The `Config` struct intentionally mixes many sources of truth; adding fields without hashing/build-stamp awareness can cause stale test results. Target cfg parsing is sensitive to rustc output format, and path semantics differ between host, target, remote runner, and stage0/staged compilers.

## Test/Build Signals
Built as part of the `compiletest` crate. Good signals are `cargo check -p compiletest` and bootstrap invocations such as `./x test tests/ui` or focused compiletest suite runs that exercise mode/config parsing.
