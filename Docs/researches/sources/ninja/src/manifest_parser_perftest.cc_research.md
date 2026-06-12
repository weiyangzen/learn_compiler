# Research: sources/ninja/src/manifest_parser_perftest.cc

## Purpose
Standalone performance test for loading large synthetic manifests and optionally evaluating all edge commands.

## Important APIs/Data Structures
- `WriteFakeManifests` creates or reuses generated test data.
- `LoadManifests` constructs `State`, `RealDiskInterface`, and `ManifestParser`.
- Timing uses `GetTimeMillis` and reports min/max/average over repetitions.

## Control Flow
The program parses `-f` to skip command-evaluation measurement, ensures fake manifests exist under `build/manifest_perftest`, changes into that directory, then repeats manifest loading five times. A command-size hash prevents the evaluation loop from being optimized away.

## Dependencies
Depends on `disk_interface.h`, `graph.h`, `manifest_parser.h`, `metrics.h`, `state.h`, `util.h`, getopt, filesystem calls, and the external `misc/write_fake_manifests.py` script.

## Integration Points
Used by maintainers to detect parser or command-evaluation regressions outside the unit-test binary.

## Risks
Results depend on generated data, filesystem cache, CPU load, and Python availability. It exits directly on load failure and is not hermetic.

## Test/Build Signals
Build the perftest target and run it from Ninja's root. Stable timing and nonzero hash output indicate successful parsing and evaluation.
