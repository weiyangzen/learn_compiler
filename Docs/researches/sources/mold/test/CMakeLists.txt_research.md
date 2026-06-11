# Research: sources/mold/test/CMakeLists.txt

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/CMakeLists.txt`
CTest/QEMU test registration logic. It normalizes host architecture, detects cross-compilers and `qemu-*`, defines `add_target` to register native and emulated shell tests, and adds special handling for Power10-on-ppc64le. Integration role is matrix expansion across supported architectures; risks are environment-dependent detection (`/proc/cpuinfo`, compiler triple, qemu CPU support) and silent coverage loss when tools are missing.
