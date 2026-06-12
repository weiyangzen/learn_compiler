# Research: sources/uclibc-ng/extra/config/merge_config.sh

## Purpose
`merge_config.sh` merges a base config with one or more Kconfig fragment files, warns about overrides or redundant values, optionally runs a Kconfig target, and reports requested values that do not survive dependency resolution.

## Important APIs/Data Structures
Command options are `-h`, `-m`, `-n`, `-r`, `and -O. Important variables include MAKE`, `ALLTARGET`, `WARNREDUN`, `OUTPUT`, `INITFILE`, `MERGE_LIST`, `SED_CONFIG_EXP`, `and TMP_FILE`.

## Control Flow
The script parses options, copies the initial config to a temporary file, then for each fragment extracts mentioned `CONFIG_*` symbols. Existing matching lines are removed from the temporary file after warning about changed or redundant values, and the fragment is appended. With `-m`, the merged file is copied to `$OUTPUT/.config`. Otherwise, it runs `make KCONFIG_ALLCONFIG=$TMP_FILE ... alldefconfig` or `allnoconfig` and compares requested values against the generated `.config`.

## Dependencies
It depends on POSIX shell utilities, `sed`, `grep`, `mktemp`, `cat`, `cp`, `rm`, `and make`. It assumes Linux/Kconfig-style config syntax.

## Integration Points
It is a helper for build workflows that compose configuration fragments before invoking the Kconfig machinery.

## Risks
Several variable expansions are unquoted, so paths with spaces can break. The deletion regex can match unintended text if symbol names are not escaped, though Kconfig symbols are constrained. `clean_up` exits from traps and normal completion.

## Test/Build Signals
Useful signals include override/redundancy warnings, generated `$OUTPUT/.config`, successful `make alldefconfig` or `allnoconfig`, and mismatch reports for dependency-filtered requested values.
