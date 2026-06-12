# Research: sources/llvm-project/mlir/utils/mbr/mbr/stats.py

## Purpose
This module decides when a benchmark has enough timing measurements.

## Important APIs/Data Structures
`has_enough_measurements(measurements)` accepts a list or NumPy array and compares total measured time and sample count to configurable thresholds.

## Control Flow
Each call reads `config.cfg` next to the module. If a `[stats]` section exists, it parses `max_number_of_measurements` and `max_time_for_a_benchmark_ns`; otherwise it defaults both to `1e9`. It returns true when either total measured nanoseconds or sample count reaches the threshold.

## Dependencies
Uses `configparser`, `numpy`, and `os`.

## Integration Points
Called inside the measurement loop in `mbr/main.py`. The config file allows benchmark-wide stopping policy without changing code.

## Risks
The config filename is `config.cfg`, while discovery reads `config.ini`, so configuration conventions differ. Defaults use floats for values later compared with NumPy sizes/sums. Reading config on every loop iteration adds avoidable overhead.

## Test/Build Signals
Tests should cover empty measurements, count threshold, time threshold, missing config, and configured thresholds.
