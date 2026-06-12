# Research: sources/llvm-project/orc-rt/lib/executor/Service.cpp

## Purpose
Provides the out-of-line destructor for the `Service` base class.

## Important APIs and Data Structures
The important API is `Service::~Service() = default`, making the polymorphic base destructible through base pointers.

## Control Flow
There is no runtime control flow beyond normal virtual destruction.

## Dependencies
Depends on `Service.h`.

## Integration Points
`Session` stores `unique_ptr<Service>` instances such as native dylib and memory map services; this file supplies the required vtable/destructor definition.

## Risks
Risk is mostly linkage/ABI: removing or inlining incorrectly can affect polymorphic destruction or duplicate definitions.

## Test and Build Signals
Signals are successful executor linking and session/service tests that create and destroy services.
