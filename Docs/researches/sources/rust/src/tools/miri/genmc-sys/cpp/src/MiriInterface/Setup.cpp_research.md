# Research: sources/rust/src/tools/miri/genmc-sys/cpp/src/MiriInterface/Setup.cpp

## Purpose

This C++ source creates and configures the `MiriGenmcShim` wrapper around GenMC's `GenMCDriver`. It translates Miri-facing parameters from the cxx bridge into GenMC `Config` fields, sets the global GenMC log level, validates the resulting configuration, and chooses either verification or estimation mode.

## Important APIs/Data Structures

- `to_genmc_verbosity_level(LogLevel) -> VerbosityLevel` maps the Rust bridge `LogLevel` enum to GenMC verbosity, downgrading debug levels to `Tip` unless `ENABLE_GENMC_DEBUG` is enabled.
- `set_log_level_raw(LogLevel)` writes GenMC's global `logLevel`; comments mark it unsafe because that global is static, mutable, and non-atomic.
- `MiriGenmcShim::create_handle(const GenmcParams&, bool)` constructs `Config`, sets many GenMC knobs, validates warnings/errors, and returns `std::unique_ptr<MiriGenmcShim>`.
- `GenmcParams`, `ExecutiongraphPrinting`, and `LogLevel` come from the cxx-generated Rust header.

## Control Flow

`create_handle` starts with a default `Config`, derives graph-printing flags, selects `SC` or `RC11`, disables unsupported GenMC optimizations/features, and sets scheduling policy to `WFR` for estimation or `WF` for verification. It rejects symmetry reduction with `ERROR_ON`, validates the config, prints warnings, exits with `EUSER` on config errors, then constructs `MiriGenmcShim` with the chosen mode.

## Dependencies

This file depends on `MiriInterface.hpp`, the cxx-generated `genmc-sys/src/lib.rs.h`, and GenMC support headers for errors and verbosity. It also relies on GenMC types such as `Config`, `ModelType`, `SchedulePolicy`, `GenMCDriver::Mode`, and global `logLevel`.

## Integration Points

Rust calls `set_log_level_raw` and `MiriGenmcShim::create_handle` through `genmc-sys/src/lib.rs`. The resulting shim is consumed by Miri's GenMC execution mode to report events, schedule threads, and model-check weak memory behavior.

## Risks

The biggest risk is unsynchronized mutation of GenMC's global `logLevel`; Rust side must enforce one-time initialization before any shim use. Configuration choices here encode semantic assumptions about Rust/Miri, such as disabling GenMC initialization/static validity checks and forcing replay of completed threads. Enabling unsupported GenMC features like instruction caching, IPR, BAM, or symmetry reduction could make verification unsound for Miri.

## Test/Build Signals

This file is built through the `genmc-sys` C++/cxx integration when Miri is compiled with GenMC support. Useful signals are `./miri build --features genmc`, `./miri check --features genmc`, and GenMC-mode Miri tests that exercise estimation, graph printing, scheduling, and invalid config handling.
