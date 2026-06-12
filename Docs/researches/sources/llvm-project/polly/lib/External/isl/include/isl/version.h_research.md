# Research: sources/llvm-project/polly/lib/External/isl/include/isl/version.h

## Purpose

`version.h` declares the public function for retrieving the isl library version string.

## Important APIs and Data Structures

- `const char *isl_version(void)` returns a library-provided version string.
- No isl object types are declared or consumed by this header.

## Control Flow

There is no file-local control flow. Callers invoke `isl_version()` when they need diagnostic, feature-reporting, or compatibility information.

## Dependencies

The header has only include guards and C++ linkage guards. It does not depend on `isl_ctx` or other isl object declarations.

## Integration Points

The API can be used by build systems, bindings, command-line tools, and downstream projects such as Polly to report the embedded isl version. It is a stable low-cost include for code that should not pull in the broader isl API.

## Risks

Consumers should treat the returned pointer as immutable library storage and should not parse undocumented version formats for feature detection unless the implementation guarantees the format elsewhere. Mismatches between headers and linked library can make the reported version a useful diagnostic signal.

## Test and Build Signals

Build signals include successful inclusion from C and C++. Runtime signals include a non-null string returned from linked isl and consistency between the reported version and packaging/build metadata.
