# Research: sources/rust/src/tools/miri/src/concurrency/genmc/config.rs

## Purpose
This file parses and validates Miri's GenMC-mode configuration. It converts `-Zmiri-genmc...` command-line options into Rust-side settings and C++ GenMC parameters, then rejects or adjusts incompatible Miri settings.

## Important APIs/data structures
`GenmcConfig` stores `GenmcParams`, estimation and output flags, `LogLevel`, and verbose-output mode. `parse_arg` initializes GenMC config on first use and parses suffixes such as `log=`, `print-exec-graphs`, `estimate`, `estimation-max=`, `print-genmc-output`, and `verbose`. `validate` checks the complete `MiriConfig`.

## Control flow
Passing plain `-Zmiri-genmc` enables default GenMC mode. Other GenMC options must have a dash after the base flag and are parsed by prefix or exact match. Validation rejects disabled data-race detection, native libraries, and non-aborting isolation behavior. It disables GenMC weak-memory emulation when Miri weak-memory emulation is off, warns and disables borrow tracking, and forces fixed scheduling.

## Dependencies
The file depends on `genmc_sys` for `LogLevel`, `ExecutiongraphPrinting`, and `GenmcParams`. It also uses `MiriConfig`, `IsolatedOp`, and `RejectOpWith` from Miri configuration.

## Integration points
Miri option parsing should call `GenmcConfig::parse_arg` for `-Zmiri-genmc` flags, and startup validation should call `GenmcConfig::validate` before building the machine. The resulting `GenmcParams` are passed to the C++ GenMC driver in `genmc/mod.rs`.

## Risks
GenMC mode is intentionally restrictive; adding Miri features without validation can lead to unsound exploration. Some validation mutates user settings, such as disabling borrow tracking and forcing fixed scheduling, so user-facing warnings must remain clear. Option parsing is stringly typed and should preserve exact error messages for invalid flags.

## Test/build signals
Tests should cover valid and invalid GenMC flag suffixes, positive-only `estimation-max`, and validation failures for incompatible Miri settings. GenMC-enabled builds should also verify that parsed parameters reach the C++ driver.
