# Research: sources/llvm-project/mlir/lib/TableGen/Builder.cpp

## Purpose
Implements TableGen wrapper logic for custom builder definitions and their parameters.

## Important APIs/data structures
`Builder::Parameter` exposes parameter C++ type and optional default value. `Builder` parses `dagParams`, stores parameter metadata, and exposes optional builder body and deprecation message.

## Control Flow
Parameter type extraction accepts raw string initializers or `CArg`-like defs with a `type` field. The `Builder` constructor requires the DAG operator to be `ins`, then enforces C++-like default argument ordering: after one default value appears, all following parameters must have defaults.

## Dependencies
Depends on `Builder.h`, LLVM TableGen records, initializers, and fatal error reporting.

## Integration Points
Used by MLIR TableGen generators to emit operation, attribute, or type builder declarations/definitions.

## Risks
Malformed builder DAGs fatal-error during generation. Default ordering enforcement must match generated C++ signature rules.

## Test/build signals
Generator tests should cover string and `CArg` parameters, missing type errors, invalid `ins` DAGs, default argument ordering, builder bodies, and deprecation messages.
