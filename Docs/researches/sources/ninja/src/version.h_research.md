# Research: sources/ninja/src/version.h

## Purpose
This header declares Ninja version compatibility APIs and the global version string.

## Important APIs/data structures
It declares `extern const char* kNinjaVersion`, `ParseVersion(const std::string&, int*, int*)`, and `CheckNinjaVersion(const std::string&, int*, int*)`.

## Control flow
The header itself has no runtime flow. Callers use `ParseVersion` for extracting major/minor values and `CheckNinjaVersion` to validate manifest requirements against the running executable.

## Dependencies
The only dependency is the C++ standard `string` header. Implementation details live in `version.cc`.

## Integration points
Manifest parsing integrates with this header through `ninja_required_version`. CLI/version reporting can reference `kNinjaVersion`.

## Risks
The API exposes raw output pointers and assumes non-null callers. Compatibility logic ignores patch versions by design, which should be considered when changing version semantics.

## Test/build signals
Build success ensures the version declaration is linked with `version.cc`. Compatibility behavior should be tested through manifest parser tests or dedicated version tests.
