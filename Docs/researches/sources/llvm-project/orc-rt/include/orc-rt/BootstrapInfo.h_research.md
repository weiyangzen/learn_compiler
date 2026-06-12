# Research: sources/llvm-project/orc-rt/include/orc-rt/BootstrapInfo.h

## Purpose
Defines bootstrap symbols and values used to initialize an ORC controller's executor process control.

## Important APIs/Data Structures
`BootstrapInfo` stores a `Session &`, `SimpleSymbolTable`, and `ValueMap`. Builder aliases `InitialSymbolsBuilder` and `InitialValuesBuilder` are move-only callbacks returning `Error`.

## Control Flow
The header declares construction from explicit symbols/values and `CreateDefault`, which can populate defaults through builder callbacks. Accessors expose session, process info, symbols, and values.

## Dependencies
Depends on `Error.h`, `SimpleSymbolTable.h`, `move_only_function.h`, `sps-ci/AllSPSCI.h`, containers, and strings.

## Integration Points
Passed to `Session::attach` and consumed by `ControllerAccess::connect`. Services such as `NativeDylibManager` and `SimpleNativeMemoryMap` add bootstrap interface symbols through this object.

## Risks
The object stores a reference to `Session`, so lifetime must outlive bootstrap use. Builder callback failures are represented as `Expected<BootstrapInfo>` errors.

## Test/Build Signals
Compile coverage from `Session` and service creation. Runtime tests should check default symbol population and failure propagation from custom builders.
