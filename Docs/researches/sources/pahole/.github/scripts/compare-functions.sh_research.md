# Research: sources/pahole/.github/scripts/compare-functions.sh

## Purpose
This CI helper compares BTF function lists generated from a kernel `vmlinux` by the current pahole build versus a baseline pahole build.

## Important APIs/data structures
Important variables are `GITHUB_WORKSPACE`, `REPO_TARGET`, `VMLINUX`, `BASELINE`, and `GITHUB_STEP_SUMMARY`. It writes `functions` and `functions.<baseline>` in the kernel tree.

## Control flow
The script puts the current install on `PATH`, prints the active `pahole`, runs `pfunct --all --format_path=btf` against `vmlinux`, removes `vmlinux` and `vmlinux.o`, switches `PATH` and `PAHOLE` to the baseline install, rebuilds the kernel, generates the baseline function list, appends a summary heading, and diffs baseline against current output.

## Dependencies
It depends on Bash, current and baseline installs containing `pahole` and `pfunct`, an already-built kernel tree in `.kernel`, make, diff, and GitHub's optional step summary file.

## Integration points
`vmtest.yml` runs this after kernel build and selftests. It consumes artifacts from `build-pahole.sh` and `build-kernel.sh` and writes comparison output into the GitHub Actions summary.

## Risks
Removing `vmlinux` and `vmlinux.o` forces rebuild work and assumes these are safe generated files. `diff` returns nonzero on differences, so intentional function changes may fail the workflow unless the CI expects that. Baseline rebuild uses `make oldconfig`, which can prompt if configuration changes unexpectedly.

## Test/build signals
Useful signals are successful `pfunct` runs for both builds and either an empty diff for no behavior change or a meaningful diff in the step summary for review.
