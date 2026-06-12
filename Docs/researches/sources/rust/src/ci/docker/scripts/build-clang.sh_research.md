# Research: sources/rust/src/ci/docker/scripts/build-clang.sh

## Purpose
This script builds and installs a CI-local LLVM/Clang toolchain, including `clang`, `lld`, `bolt`, and `compiler-rt`, into `/rustroot`.

## Important APIs/Data Structures
Important variables include `LLVM=llvmorg-22.1.0-rc2`, `LLVM_BUILD_TARGETS`, `GCC_BUILD_TARGET`, `GCC_VERSION`, and `INC`. The `hide_output` helper from `shared.sh` wraps long CMake and Make phases.

## Control Flow
It downloads an LLVM source archive, configures `clang-build` with GCC from `/rustroot`, disables unneeded compiler-rt components, selects target backends, passes GCC plugin include paths, builds with `make`, installs, and removes sources.

## Dependencies
It depends on CMake, Make, curl, tar, `/rustroot/bin/gcc`, `/rustroot/bin/g++`, GCC plugin headers, and the shared Docker script helper.

## Integration Points
Dockerfiles use it to prepare compiler infrastructure for Rust builders. `src/ci/scripts/install-clang.sh` tracks a related LLVM version for host CI setup.

## Risks
Version skew between GCC plugin paths and `GCC_VERSION`, missing `LLVM_BUILD_TARGETS`, or changes in LLVM CMake options can break the image build. The i686 plugin-target workaround is path-sensitive.

## Test/Build Signals
Success is `make install` placing Clang tools in `/rustroot`; downstream Rust bootstrap and LLVM builds are the real validation.
