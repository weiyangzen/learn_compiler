# Research: sources/llvm-project/third-party/benchmark/src/commandlineflags.cc

## Purpose
Implements parsing of benchmark flags from environment variables and command-line strings.

## Important APIs/Data Structures
Implements `BoolFromEnv`, `Int32FromEnv`, `DoubleFromEnv`, `StringFromEnv`, `KvPairsFromEnv`, `ParseBoolFlag`, `ParseInt32Flag`, `ParseDoubleFlag`, `ParseStringFlag`, `ParseKeyValueFlag`, `IsFlag`, and `IsTruthyFlagValue`. Internal helpers include `ParseInt32`, `ParseDouble`, `ParseKvPairs`, `FlagToEnvVar`, and `ParseFlagValue`.

## Control Flow
Environment helpers uppercase the flag name, read that environment variable, parse the value, and return defaults on absence or parse failure. Command-line helpers match `--flag` or `--flag=value`, parse into typed outputs, and report success/failure to the caller. Truthiness treats empty strings and most alphanumeric values as true except false-like prefixes/words.

## Dependencies
Depends on `commandlineflags.h`, C parsing functions, string/cctype/cstring utilities, `<iostream>`, `<limits>`, `<map>`, and `string_util.h` for splitting key-value lists.

## Integration Points
`benchmark.cc` defines global flags with macros from `commandlineflags.h` and calls these parsing functions in `ParseCommandLineFlags`. Reporter and runner files declare/use the resulting `FLAGS_*` globals.

## Risks
Flag-to-environment conversion only uppercases the flag name and does not add a `BENCHMARK_` prefix beyond names already containing it. `ParseKeyValueFlag` mutates the provided map incrementally and silently ignores duplicate insertions through `emplace`. Numeric parsing uses C functions and diagnostic text rather than exceptions.

## Test/Build Signals
Signals include parsing of bool shorthand, typed `--flag=value` forms, invalid numeric diagnostics, environment override behavior, key-value context parsing, and removal of recognized flags from `argv` by `benchmark.cc`.
