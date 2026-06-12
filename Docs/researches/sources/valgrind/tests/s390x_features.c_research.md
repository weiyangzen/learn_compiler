# Research: sources/valgrind/tests/s390x_features.c

## Purpose
This probe reports selected s390x CPU facilities and optionally checks that the host machine model lies within a requested model range.

## Important APIs/Data Structures
Important data structures are `model_info`, the chronologically sorted `models` array, facility-bit macros `FAC_BIT` and `HAVE_VX`, and helper functions `get_num_facility_dw`, `clear_facilities`, `stfle`, `locate_model`, `get_host`, and `go`.

## Control Flow
On s390x, it reads the facility-list size and contents with `stfle`, maps feature names to facility bits and HWCAP checks, optionally parses `/proc/cpuinfo` to find the oldest host model, interprets exact or ranged model specs using `:`, and returns match status. `main` also supports `!feature` inversion for feature-only checks.

## Dependencies
Depends on s390x inline assembly, Linux `/proc/cpuinfo`, glibc `getauxval` when available, POSIX file APIs, and `VGA_s390x`.

## Integration Points
Used by s390x regression tests to gate vector, message-security, miscellaneous-instruction, and model-specific instruction cases.

## Risks
The model table must stay current as new machines appear. The comment contains a typo about `dewest` capabilities but behavior selects the oldest model found. Non-glibc or old glibc builds may underreport HWCAP-backed features.

## Test/Build Signals
Exit status is the test signal: 0 feature/model match, 1 absent or model mismatch, 2 unrecognized/non-s390x, 3 usage or invalid CPU specification.
