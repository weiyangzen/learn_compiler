# Research: sources/rust/library/stdarch/ci/docker/x86_64-unknown-linux-gnu/cpuid.def

## Purpose
This file defines synthetic CPUID leaves for x86_64 Linux Docker/intrinsic testing, based on Intel SDE future CPUID data with local modifications for AVX512 VP2INTERSECT support.

## Important APIs/Data Structures
- Header metadata: Intel copyright/license notice and `CPUID_VERSION = 1.0`.
- CPUID rows map input `EAX`/`ECX` values to output `EAX`/`EBX`/`ECX`/`EDX` registers.
- Covered leaves include basic vendor and feature leaves, deterministic cache, extended features, XCR0-related state enumeration, Key Locker, AMX tile/palette, AVX10, and extended `0x80000000` leaves.

## Control Flow
The file has no shell or Rust control flow. It is consumed by tooling that emulates or constrains CPUID responses during x86_64 tests.

## Dependencies
It depends on the expected `cpuid.def` format of the underlying emulator/tooling, likely Intel SDE in the Docker image. Its feature bits must align with Rust's x86 feature detector and stdarch intrinsic tests.

## Integration Points
The x86 detector in `std_detect/src/detect/os/x86.rs` reads CPUID leaves matching many rows here, including leaf 7 subleaves, leaf 0x19, leaf 0x1e, and leaf 0x24. The CI x86_64 Docker environment uses this file to expose future-feature combinations for instruction and intrinsic testing.

## Risks
Incorrect bit patterns can cause tests to compile or run against features the emulated environment does not actually support. Future CPUID leaf interpretation changes can make this file stale. License header constraints matter because the file is copied from Intel material.

## Test/Build Signals
Successful x86_64 Docker intrinsic and runtime tests provide practical validation that the CPUID definition is accepted by the tooling and matches expected feature availability. Failures may appear as detection mismatches, illegal instructions, or skipped/missing intrinsic coverage.
