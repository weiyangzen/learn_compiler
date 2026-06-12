# Research: sources/uclibc-ng/extra/scripts/randconfig.sh

## Purpose
This script repeatedly builds random uClibc configurations for one architecture until a `STOP` file appears.

## Important APIs/Data Structures
Environment inputs include `AWK`, `ARCH`, `NCPU`, `and make arguments. It writes .config.allconfig to force TARGET_$ARCH=y`, `logs failed builds to FAILED.NNNNN.config and FAILED.NNNNN.log`, `and uses mk.log` as the transient build log.

## Control Flow
It detects CPU count, then loops while `STOP is absent: runs make randconfig`, `make silentoldconfig`, `builds with parallel make`, `archives failures`, `and runs make distclean`.

## Dependencies
It depends on shell, AWK, `/proc/cpuinfo` when available, make targets, and a writable source tree.

## Integration Points
This is a stress/regression tool for Kconfig and broad compile coverage.

## Risks
The script modifies `.config`, creates many failure artifacts, and runs until explicitly stopped. It invokes plain `make` for build and distclean in some places, so custom make command variables are not honored consistently.

## Test/Build Signals
Failure artifacts indicate configurations that did not build. Absence of new `FAILED.*` files during a run suggests random configurations are building successfully.
