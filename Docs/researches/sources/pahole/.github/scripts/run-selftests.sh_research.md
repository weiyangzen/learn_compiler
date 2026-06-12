# Research: sources/pahole/.github/scripts/run-selftests.sh

## Purpose
This CI helper runs pahole's test suite against the kernel `vmlinux` produced earlier in the workflow.

## Important APIs/data structures
Key variables are `GITHUB_WORKSPACE`, `VMLINUX`, and `SELFTESTS`. It exports the current pahole install into `PATH` and passes `vmlinux=$VMLINUX` to the test runner.

## Control flow
The script enters the `tests` directory, prepends `install/usr/local/bin` to `PATH`, prints the active `pahole`, prints its version, and executes `./tests` with the `vmlinux` environment variable set.

## Dependencies
It depends on Bash, a built `pahole`, a kernel `.kernel/vmlinux`, and the repository's `tests/tests` runner.

## Integration points
`vmtest.yml` calls this after the kernel build. It validates that the current pahole build works against real kernel BTF/debug data before function comparison.

## Risks
The script assumes `tests` exists and contains an executable named `tests`. Failures in the test runner propagate due to shell default behavior only if the command exits nonzero as the final command; there is no explicit `set -e`. The kernel build artifact path must match prior steps.

## Test/build signals
Success is the `./tests` runner exiting zero after reporting the current pahole version.
