# Research: sources/llvm-project/orc-rt/unittests/DirectCaller.h

## Purpose
Defines a direct wrapper-function caller test harness that invokes ORC wrapper functions without a full session transport.

## Important APIs and Data Structures
Important types are `DirectCaller`, nested `DirectResultSender`, `DirectResultSenderImpl`, stored `orc_rt_SessionRef`, and `orc_rt_WrapperFunction` function pointer.

## Control Flow
A test passes serialized argument bytes to `DirectCaller`; it invokes the wrapper function with a synthetic result sender, captures the returned `WrapperFunctionBuffer`, and forwards it to the result handler.

## Dependencies
Depends on `WrapperFunction.h`, memory utilities, and C wrapper-function ABI types.

## Integration Points
Used by MemoryAccessSPSCI and NativeDylibManagerSPSCI tests to exercise wrapper serialization and handler code in-process.

## Risks
Risks include the harness masking real session/transport behavior, incorrect lifetime of result senders, or failure to model out-of-band error propagation.

## Test and Build Signals
Signals are SPSCI tests receiving expected direct-call results through this helper.
