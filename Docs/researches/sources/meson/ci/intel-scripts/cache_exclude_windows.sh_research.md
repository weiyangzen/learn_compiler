# Research: sources/meson/ci/intel-scripts/cache_exclude_windows.sh

## Purpose
Azure CI helper that removes unnecessary Intel oneAPI files from the Windows cache before saving it.

## Important APIs/Data Structures
Important interface is a Bash script invoked from `azure-pipelines.yml` after Intel Fortran installation. It operates on installed oneAPI paths and uses filesystem removal commands to shrink cache contents.

## Control Flow
Control flow is linear cleanup: identify large or unneeded installed files/directories and delete them so the Azure cache contains only required compiler components.

## Dependencies
Depends on Bash in the Azure Windows environment and the expected Intel oneAPI installation layout under `C:\Program Files (x86)\Intel\oneAPI` or equivalent mounted paths.

## Integration Points
Integrates with Azure `Cache@2` by reducing cache size and avoiding unnecessary files in restored compiler installations.

## Risks
Risks include deleting files later needed by Fortran/MSVC activation, Intel layout changes, path quoting issues on Windows, and cache keys not changing when cleanup logic changes.

## Test/Build Signals
Signals are successful execution during Azure cache preparation and subsequent test jobs that can activate and use ifort from the restored cache.
