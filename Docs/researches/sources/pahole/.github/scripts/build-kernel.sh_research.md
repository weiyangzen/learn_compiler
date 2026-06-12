# Research: sources/pahole/.github/scripts/build-kernel.sh

## Purpose
This CI helper builds a Linux kernel tree using the just-built pahole binary, preparing a kernel image suitable for BTF/selftest comparisons.

## Important APIs/data structures
Key environment variables are `GITHUB_WORKSPACE`, `INPUTS_ARCH`, `REPO`, `REPO_BRANCH`, `REPO_TARGET`, `PATH`, and `PAHOLE`. It expects installation output under `install/usr/local/bin`.

## Control flow
The script exports the current pahole installation into `PATH`, prints and versions it, clones the kernel repository into `.kernel` if needed, checks out the requested branch, concatenates BPF selftest config fragments into `.config`, optionally adds `config.vm`, runs `make olddefconfig` and `make prepare`, prints `.config`, then builds the whole kernel in parallel.

## Dependencies
It depends on Bash, git, make, a Linux kernel source tree, compiler/toolchain packages supplied by the CI environment, and the pahole binary produced by `build-pahole.sh`.

## Integration points
`vmtest.yml` calls this after building pahole and fetching kernel sources. `compare-functions.sh` and `run-selftests.sh` consume the resulting `.kernel/vmlinux` and prepared kernel tree.

## Risks
`git checkout` without fetch may fail if the target branch is unavailable in an existing clone. The full kernel build is resource-intensive and can be slow. Config fragment names depend on kernel selftest layout and architecture. The script assumes `install/usr/local/bin/pahole` exists and is executable.

## Test/build signals
Signals are successful `pahole --version`, kernel config generation, `make prepare`, and full `make all` completion.
