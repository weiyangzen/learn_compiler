# Research: sources/pahole/tests/default_vmlinux_btf.sh

## Purpose
`default_vmlinux_btf.sh` checks that `pahole` handles missing default vmlinux BTF gracefully instead of crashing or producing no diagnostic output.

## Important APIs/Data Structures
The script uses `test_lib.sh` helpers and a `softfail_count` path. It sets `PAHOLE_VMLINUX_BTF_FILENAME=foobar` to force an invalid default BTF path.

## Control Flow
The test disables core dumps, runs `pahole -F btf list_head` with the bad BTF environment and counts stderr/stdout lines. If there are zero lines, it records a soft failure. It then attempts a no-argument `pahole` check for missing debug info, but immediately assigns `nr_lines=0`, forcing that branch to soft-fail. Finally it calls `check_softfail` and exits pass or fail.

## Dependencies
It depends on Bash, `pahole`, `wc`, and helpers from `test_lib.sh`.

## Integration Points
This script targets `pahole.c` default BTF/vmlinux discovery and error-reporting paths, including the `PAHOLE_VMLINUX_BTF_FILENAME` environment override mentioned in the RPM changelog.

## Risks
The line `nr_lines=0` after the second `pahole` invocation appears to override the measured value, making the second check always count as a soft failure. The final condition checks for return code `2`, while `check_softfail()` returns `1` on soft failures in `test_lib.sh`, so the fail/pass logic may not match the helper contract.

## Test/Build Signals
The intended signal is that bad default BTF paths produce visible diagnostics and no crash. Current script behavior should be reviewed because the forced `nr_lines=0` weakens its reliability.
