# Research: sources/llvm-project/third-party/benchmark/src/commandlineflags.h

## Purpose
Declares the lightweight flag system used internally by the benchmark library.

## Important APIs/Data Structures
Defines `FLAG`, `BM_DECLARE_*`, and `BM_DEFINE_*` macros for bool, int32, double, string, and key-value-pair flags. Declares environment and command-line parsing functions plus `IsFlag` and `IsTruthyFlagValue`.

## Control Flow
Definition macros initialize globals from environment variables at static initialization time. Declaration macros expose those globals to other translation units. Parsing functions are implemented in `commandlineflags.cc` and used by `benchmark.cc`.

## Dependencies
Depends on `<cstdint>`, `<map>`, `<string>`, and `benchmark/export.h`.

## Integration Points
`benchmark.cc` owns the definitions for benchmark flags. `benchmark_runner.h` declares runner-relevant flags so `benchmark_runner.cc` can read them. Reporter and output code consumes the configured values.

## Risks
The macro-based global flag system is process-global and not namespaced beyond `FLAGS_`. Static initialization order can matter for environment-derived defaults. The API is intentionally simple and does not support advanced flag syntaxes.

## Test/Build Signals
Signals include successful global flag linkage, environment default tests, command-line parsing tests, and shared-library export of flag globals.
