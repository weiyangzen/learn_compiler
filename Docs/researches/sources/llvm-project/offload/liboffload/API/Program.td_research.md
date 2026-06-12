# Research: sources/llvm-project/offload/liboffload/API/Program.td

## Purpose
This TableGen file defines liboffload APIs for creating, validating, and destroying device programs from binary images.

## Important APIs and Data Structures
It defines `olCreateProgram`, `olIsValidBinary`, and `olDestroyProgram`, using device and program handles plus raw program data pointers and sizes.

## Control Flow
`olCreateProgram` copies program binary data and returns a program handle. `olIsValidBinary` checks compatibility without loading the image. `olDestroyProgram` releases resources associated with a program handle.

## Dependencies
It depends on common result/handle definitions, device handles, program handles, and backend implementations capable of validating and loading binary images.

## Integration Points
Program handles are the source of symbols used by kernel launch APIs and memory symbol APIs. Device compatibility checks should align with platform/backend binary formats.

## Risks
The API requires implementations to copy `ProgData`, so failure to do so creates lifetime bugs. Validation and creation must agree on binary compatibility semantics.

## Test and Build Signals
Valid/invalid binary tests, create/destroy lifecycle tests, invalid device/program handle tests, and subsequent symbol lookup/kernel launch tests validate this API.
