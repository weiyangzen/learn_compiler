# Research: sources/llvm-project/offload/test/tools/llvm-omp-device-info.c

## Purpose
Smoke test for the `%offload-device-info` lit substitution and the `llvm-offload-device-info` tool output.

## Important APIs/data structures
No C APIs are executed from the source body; the test is entirely in `RUN`/`CHECK` directives invoking `%offload-device-info`.

## Control flow
Lit runs the installed tool and pipes stdout through FileCheck, requiring at least one device and a bracketed device section.

## Dependencies
Depends on LLVM lit substitutions, Clang offload compilation, libomptarget/liboffload runtime support, and FileCheck.

## Integration points
Integrated as the lit smoke test for the `llvm-offload-device-info` command-line utility.

## Risks
This is intentionally broad: it can fail because no device is visible, because liboffload initialization fails, or because output headings change.

## Test/build signals
FileCheck requires `Num Devices: {{[1-9].*}}` and a nonempty `[device]` header.

## Source notes
This report covers only `sources/llvm-project/offload/test/tools/llvm-omp-device-info.c` (6 source lines) from work item `group_006395`.
