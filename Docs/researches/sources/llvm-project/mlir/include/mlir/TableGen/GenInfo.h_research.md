# Research: sources/llvm-project/mlir/include/mlir/TableGen/GenInfo.h

## Purpose
This header declares the registration record for mlir-tblgen generator backends.

## Important APIs/Data Structures
`GenFunction` is a `std::function<bool(const llvm::RecordKeeper &, raw_ostream &)>` returning whether generation failed. `GenInfo` stores a command-line argument, description, and generator function, and exposes `invoke`, `getGenArgument`, and `getGenDescription`. `GenRegistration` registers a generator from static initialization.

## Control Flow
A backend defines a static `GenRegistration`. At tool startup the registration adds a `GenInfo` entry to the global generator registry. Command-line parsing selects a `GenInfo`, and mlir-tblgen invokes it with the loaded records and output stream.

## Dependencies
It depends on `LLVM.h`, LLVM `StringRef`, C++ function support, and forward-declared `RecordKeeper`.

## Integration Points
`GenNameParser` exposes registered generators as command-line choices. All mlir-tblgen backends use this mechanism to add new `-gen-*` actions.

## Risks
Static initialization order and duplicate generator arguments must be managed by the implementation. Generator return values follow LLVM convention where `true` means failure, which can be easy to invert.

## Test/Build Signals
Tests should register a small generator, verify it appears in command-line options, invoke it with a record keeper, and check success/failure propagation.
