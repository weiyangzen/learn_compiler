# Research: sources/llvm-project/mlir/test/Integration/Dialect/LLVMIR/CPU/X86/lit.local.cfg

## Purpose
This lit config restricts LLVMIR CPU X86 integration tests to x86_64 hosts.

## Important APIs/Data Structures
It imports `platform` and checks `platform.machine()`.

## Control Flow
If the detected machine is not `x86_64`, the directory is marked unsupported.

## Dependencies
It depends on Python platform detection and lit's `config`.

## Integration Points
It protects X86-specific LLVMIR integration tests from running on non-X86 hosts.

## Risks
The check does not account for emulation or alternate machine strings such as `AMD64`.

## Test/Build Signals
The directory is eligible only when `platform.machine()` returns `x86_64`.
