# Research: sources/ninja/misc/write_fake_manifests.py

## Purpose

`write_fake_manifests.py` generates large, deterministic Ninja manifest trees and optional fake C++ source files for manifest parser performance testing. The generated structure resembles Chromium-scale nontrivial builds.

## Important APIs/Data Structures

- `paretoint()` and `moar()` generate skewed counts and synthetic names.
- `GenRandom` tracks unique target names and defines and creates paths, source/object pairs, and define lists.
- `Target` represents a generated library or executable with name, subninja path, objects, output, dependencies, defines, and compile-depend stamp flag.
- `write_target_ninja()`, `write_sources()`, and `write_master_ninja()` emit subninja files, fake source/header files, and the top-level `build.ninja`.
- `FileWriter()` is a context manager wrapping `ninja_syntax.Writer`.

## Control Flow

`main()` parses output directory, target count, seed, and optional source directory settings, seeds Python's random module, generates `Target` objects, writes one subninja per target, optionally writes fake C++ sources and headers, and finally writes the master `build.ninja`. `random_targets()` creates many static libraries with sparse dependencies and one executable that depends on all libraries.

## Dependencies

The script depends on Python `argparse`, `contextlib`, `os`, `random`, `sys`, typing helpers, and the sibling `ninja_syntax` module. Generated manifests assume common build tools such as `c++`, `ar` or `libtool`, `rm`, and `touch`.

## Integration Points

This is a workload generator for Ninja parser and build startup performance. It exercises `ninja_syntax.Writer`, manifest parser support for subninjas, depfiles, pools, phony aliases, static archives, link rules, and large numbers of edges.

## Risks

The generated C++ source is intentionally synthetic and may not be warning-clean or portable beyond the intended benchmark path. Directory creation ignores broad `OSError`, which can hide permission problems. The deterministic default seed is useful for repeatability but can underrepresent parser edge cases. Large target counts can generate substantial disk usage.

## Test/Build Signals

Run `python3 sources/ninja/misc/write_fake_manifests.py /tmp/fake-ninja` and then parse with `./ninja -C /tmp/fake-ninja -n`. With `--sources`, a dry run or real build can exercise generated compilation commands if the platform toolchain is available.
