# Research: sources/nasm/travis/test/vmx.json

## Purpose
This JSON registers the 64-bit VMX/SVM instruction encoding test.

## Important APIs/Data Structures
It defines `id` `vmx`, `format` `elf64`, `source` `vmx.asm`, `option` `-Ox`, and targets for `vmx.o` and `vmx.stderr`.

## Control Flow
The test runner assembles the source as an optimized ELF64 object and compares both object output and diagnostics.

## Dependencies
It depends on NASM's ELF64 backend and the Travis JSON harness.

## Integration Points
This fixture tests virtualization instruction bytes in an object-file context rather than flat binary.

## Risks
Changing the format to `bin` would lose object-level coverage. Removing stderr comparison could hide new warnings for unusual prefixes.

## Test/Build Signals
Passing output is a stable `vmx.o` and expected stderr.
