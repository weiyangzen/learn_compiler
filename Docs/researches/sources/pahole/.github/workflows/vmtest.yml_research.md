# Research: sources/pahole/.github/workflows/vmtest.yml

## Purpose
This reusable GitHub Actions workflow builds pahole, builds a Linux kernel with that pahole, runs selftests, and compares generated BTF function lists against a baseline.

## Important APIs/data structures
It is triggered by `workflow_call` with inputs `runs_on`, `arch`, `kernel`, `pahole`, and `llvm-version`. The single `vmtest` job runs on the requested runner and uses external actions `actions/checkout@v4`, `libbpf/ci/setup-build-env@v3`, and `libbpf/ci/get-linux-source@v3`.

## Control flow
The workflow checks out the repository, sets up a build environment with requested pahole/arch/LLVM parameters, runs `build-pahole.sh`, fetches Linux source into `.kernel`, runs `build-kernel.sh`, runs `run-selftests.sh`, and finally runs `compare-functions.sh`.

## Dependencies
Dependencies include GitHub reusable workflow support, libbpf CI actions, kernel source availability from bpf-next, and all local scripts under `.github/scripts`.

## Integration points
`test.yml` and `ondemand.yml` invoke this workflow. It is the shared implementation for automated and manual kernel/BTF validation.

## Risks
The workflow is long-running and chains expensive steps, so failures late in the job can waste build time. It uses external actions by major version tags, which may change behavior over time. The `kernel` input is declared but the source checkout step hardcodes bpf-next and does not visibly pass the input to `get-linux-source`.

## Test/build signals
Passing this workflow indicates the complete path from pahole build through kernel build, selftests, and function diff completed on the requested architecture and runner.
