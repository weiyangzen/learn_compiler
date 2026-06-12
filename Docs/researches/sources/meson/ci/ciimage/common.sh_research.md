# Research: sources/meson/ci/ciimage/common.sh

## Purpose
Shared Bash helper library sourced by Meson CI image install scripts.

## Important APIs/Data Structures
Important data structures are `base_python_pkgs` and `python_pkgs` arrays. Important functions are `dub_fetch`, `install_minimal_python_packages`, and `install_python_packages`.

## Control Flow
When sourced, strict shell tracing/error behavior is enabled. `dub_fetch` retries D package fetches up to 24 times with increasing sleeps. The Python install helpers remove Python `EXTERNALLY-MANAGED` markers and run `python3 -m pip install` with either base or extended dependency arrays plus caller-provided extras.

## Dependencies
Depends on Bash, `dub`, `python3`, `pip`, writable Python library marker paths, and network access for package downloads.

## Integration Points
Sourced by each `ci/ciimage/*/install.sh` script to standardize Python package installation and D package retry behavior across Linux distributions.

## Risks
Risks include removing externally-managed markers in distro Python installations, retry loops extending image build time, package lists drifting from test requirements, and `set -x` exposing command details in CI logs.

## Test/Build Signals
Signals are successful image install scripts, pip-installed test dependencies in images, and reliable D package prefetch/build steps despite transient registry failures.
