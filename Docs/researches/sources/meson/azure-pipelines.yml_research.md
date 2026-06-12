# Research: sources/meson/azure-pipelines.yml

## Purpose
Azure Pipelines configuration for Meson's Windows/MSVC/Intel Fortran CI coverage.

## Important APIs/Data Structures
Important structures are branch/path `trigger` and `pr` filters, variables for CI and Intel oneAPI URLs/components, a `vs2022` job with a matrix entry, cache task for oneAPI, conditional Intel compiler installation, Chocolatey dependency installation, Python setup, Intel environment activation, and execution of `ci/run.ps1`.

## Control Flow
Azure evaluates triggers, restores or creates the oneAPI cache when `ifort` is enabled, installs missing compiler components, installs auxiliary Windows tools, selects Python 3.10, activates the Intel/MSVC environment, and delegates actual Meson test execution to the PowerShell CI runner.

## Dependencies
Depends on Azure hosted `windows-2022`, Chocolatey, Intel oneAPI installer scripts, Python tool installer, and `ci/run.ps1`.

## Integration Points
Complements GitHub Actions Windows coverage by exercising Azure-specific infrastructure and Intel Fortran integration.

## Risks
Risks include external Intel installer URL drift, cache contents becoming stale or too large, Windows runner changes, and conditions tied to matrix variables not matching future job names.

## Test/Build Signals
Signals are Azure job success, cache hit/miss behavior, Intel compiler activation logs, and `MESON_CI_JOBNAME=azure-...` test output from `ci/run.ps1`.
