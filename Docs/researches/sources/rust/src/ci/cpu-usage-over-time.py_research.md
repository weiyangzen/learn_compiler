# Research: sources/rust/src/ci/cpu-usage-over-time.py

## Purpose

This CI utility samples system CPU idle percentage once per second and prints CSV data for later upload/analysis.

## Important APIs and Data Structures

The main abstraction is a platform-specific `State` class selected for Linux, Windows, or macOS. Each implementation captures CPU counters and exposes `idle_since(prev)`. The script outputs a `Time,Idle` header and then timestamp/idle-percentage rows forever.

## Control Flow

At startup it selects counter APIs by `sys.platform`: `/proc/stat` on Linux, `GetSystemTimes` through ctypes on Windows, and `host_statistics` through libc on macOS. The loop sleeps one second, captures the next state, computes idle delta over total delta, prints UTC-ish ISO timestamp plus idle value, flushes stdout, and repeats.

## Dependencies

It depends on OS-specific CPU accounting APIs, Python standard modules `datetime`, `sys`, `time`, and ctypes on Windows/macOS. Citool's CPU loader expects the emitted CSV shape.

## Integration Points

CI scripts run this alongside builds and upload the CSV artifact. `citool upload-build-metrics` later reads the CSV and sends an aggregate metric to Datadog.

## Risks

Counter semantics differ across OSes; idle percentage can be misleading if counters wrap or total delta is zero. The process is infinite and must be supervised by CI. Format changes affect downstream parsers.

## Test and Build Signals

Signals are CSV output beginning with `Time,Idle`, one row per second, successful execution on Linux/Windows/macOS builders, and downstream parsing by citool.
