# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinDialect.h

## Purpose
`BuiltinDialect.h` declares the C++ entry point for MLIR's builtin dialect, the dialect that contains IR-validity-critical attributes, types, and operations. It also defines the dialect version object used by builtin bytecode/versioning infrastructure.

## Important APIs/Data Structures
`BuiltinDialectVersion` derives from `mlir::DialectVersion`, stores an `int64_t version`, exposes `getVersion()`, `getCurrentVersion()` returning version `0`, and defines ordering through `operator<`.

The actual `BuiltinDialect` class declaration is generated through `mlir/IR/BuiltinDialect.h.inc`, which is produced from `BuiltinDialect.td`. The header includes bytecode implementation support and the base dialect class so the generated dialect can register and parse/print builtin IR constructs.

## Control Flow
Consumers include this header to gain access to `BuiltinDialect` and its version type. During context/dialect loading, generated dialect code registers builtin operations, attributes, location attributes, and types. Bytecode readers/writers can query or set the version object through the generated dialect implementation.

## Dependencies
The file depends on `mlir/Bytecode/BytecodeImplementation.h`, `mlir/IR/Dialect.h`, and the generated `BuiltinDialect.h.inc`. Its generated class depends on definitions from the corresponding TableGen dialect file and on registration functions implemented elsewhere.

## Integration Points
This is included by builtin attribute, type, operation, parser, printer, and bytecode implementation code. `BuiltinDialectVersion` integrates with bytecode version negotiation. The generated dialect class is the registration anchor for all builtin IR constructs.

## Risks
The current version is hard-coded to `0`; any future version change requires coordinated bytecode reader/writer compatibility work. Generated include availability is mandatory for the header to compile. Because the builtin dialect is foundational, registration failures or parser/printer changes can break broad MLIR functionality.

## Test/Build Signals
Build signals include successful generation of `BuiltinDialect.h.inc` and compilation of dialect registration code. Tests should confirm the builtin dialect loads in a fresh `MLIRContext`, registers expected builtin attributes/types/ops, reports the current dialect version, and round-trips bytecode with version metadata.
